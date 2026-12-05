# SOPS

This cluster uses AGE keys to encrypt and decrypt secrets using SOPS. Each top-level directory uses a unique encryption key.

| Directory | Private key | Public key |
| --------- | ----------- | ---------- |
| apps | cluster secret: `sops-age-apps` | [apps/.sops.yaml](apps/.sops.yaml) |
| infrastructure | cluster secret: `sops-age-infrastructure` | [infrastructure/.sops.yaml](infrastructure/.sops.yaml) |

These cluster secrets were created in the cluster outside of GitOps. See the [generalized setup](#generalized-setup) instructions below.

---

## To encrypt a secret

Create a normal Kubernetes secret.

```bash
kubectl create secret generic secret-name -n namespace \
--from-literal=secret-field=super_secret_value_goes_here \
--dry-run=client -o yaml > secret.yaml
```

Then, encrypt the secret using the public key.

```bash
sops --encrypt --encrypted-regex '^(data|stringData)$' secret.yaml > sops-secret.yaml
# remove the plain-text secret
rm secret.yaml
```

Without specifying a public key, the `sops --encrypt` command will use the `.sops.yaml` configuration that corresponds to the directory in which the command is run.

---

## Generalized setup

SOPS and AGE are included in the dev container. To create an AGE key:

```bash
age-keygen -o age.agekey
```

Pass that key into the cluster. This contains the private key, so DO NOT commit this file to git.

```bash
cat age.agekey |
kubectl create secret generic {secret_name} \
--namespace=flux-system \
--from-file=age.agekey=/dev/stdin
```

Create a SOPS config in the cluster repository with the public key. This is safe to commit.

```yaml
# .sops.yaml
creation_rules:
  - path_regex: .*.yaml
    encrypted_regex: ^(data|stringData)$
    age: {PUBLIC_KEY}
```

Finally, add the decryption block to the relevant Kustomization manifest.

> [!NOTE]
> Do not add this to the primary Flux-generated Kustomization (gotk-sync.yaml). This file is regenerated whenever Flux upgrades occur.

```yaml
  decryption:
    provider: sops
    secretRef:
      name: {secret_name}
```

Once these changes are committed, Flux will now use SOPS to decrypt your SOPS encrypted secrets.

---

## Encryption key rotation

To rotate an encryption key, use the following process. (details for each step below)

1. Update the cluster secret to include both the old and new private keys.
2. Add the new public key to the relevant `.sops.yaml` configuration, making sure it contains **BOTH** public keys.
3. Update the keys for all relevant encrypted secret files, which will encrypt them for **BOTH** keys.
4. Commit, reconcile, and verify this change.
5. Remove the old public key from the relevant `.sops.yaml` configuration, leaving the new one.
6. Update the keys again for all relevant encrypted secret files, which will remove the old encryption.
7. Commit, reconcile, and verify this change.
8. Remove the old private key from the cluster secret.

### Update the cluster secret

This command assumes the old private key is in an `old.agekey` file while the new private key is in an `age.agekey` file.

```bash
kubectl create secret generic {secret_name} \
  -n flux-system \
  --from-file=old.agekey=old.agekey \
  --from-file=age.agekey=age.agekey
```

If the name of the secret is changing, update the relevant Kustomization `spec.decryption.secretRef.name` and commit that. Skip this if the name of the secret is staying the same.

Then, make sure everything is good with the updated key.

```bash
flux reconcile kustomization flux-system --with-source
flux get kustomizations
```

### Add the new public key to the `.sops.yaml` configuration

Include both public keys in the relevant `.sops.yaml` file.

```yaml
creation_rules:
  - path_regex: .*.yaml
    encrypted_regex: ^(data|stringData)$
    age: >-
      {old_public_key},
      {new_public_key}
```

> [!NOTE]
> Do not miss the `,` between the two public keys.

### Update the keys for all relevant secret files

Do this all at once.

```bash
# Navigate to the directory.
cd {directory}
# Run sops updatekeys on all relevant files in the directory.
find -name '*.yaml' -exec grep -l 'sops:' {} + | xargs sops updatekeys -y
```

This will update all the secret files so that **EITHER** key can decrypt them.

Commit and reconcile these changes. Then, make sure everything is good with the updated secrets.

```bash
flux reconcile kustomization flux-system --with-source
flux get kustomizations
```

### Remove the old public key

Remove the old public key from the relevant `.sops.yaml` file, leaving only the new public key.

```yaml
creation_rules:
  - path_regex: .*.yaml
    encrypted_regex: ^(data|stringData)$
    age: {new_public_key}
```

### Update the keys again

Again, do this all in one command.

```bash
# Navigate to the directory.
cd {directory}
# Run sops updatekeys on all relevant files in the directory.
find -name '*.yaml' -exec grep -l 'sops:' {} + | xargs sops updatekeys -y
```

This will remove the old key from the recipients of each file.

Commit and reconcile these changes. Then, make sure everything is good with the updated secrets.

```bash
flux reconcile kustomization flux-system --with-source
flux get kustomizations
```

### Remove the old private key

Once everything is verified, it's safe to remove the old private key.

> [!NOTE]
> Once the old key is removed, rollbacks to previous git commits will not be possible, as Flux will no longer be able to decrypt the secret files that used the old key.

```bash
kubectl create secret generic {secret_name} \
  -n flux-system \
  --from-file=age.agekey=age.agekey
```
