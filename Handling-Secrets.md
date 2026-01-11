# Secrets

There are two ways of handling secrets. With an external secrets provider, or encrypting the secret and transmitting. If following a 12 factor approach and GitOps (my preferred) we want to store everything for creating an application in the repo. Storing secrets this way is dangerous. 

We have two options (maybe more, but these are the ways in my mind). Encrypt the files in the repo with strong encryption and only allow authed people to decrypt (git-crypt with gpg stuff) or find a way to store the files that is secure (SOPS and AGE).

I've got a better way that I try out in my homelab. Sealed secrets. https://github.com/bitnami-labs/sealed-secrets

## Usage
Follow the installation docs.

The command to install using help is `helm install sealed-secrets -n kube-system --set-string fullnameOverride=sealed-secrets-controller sealed-secrets/sealed-secrets`

With this, the Controller will be installed in kube-system and the crd will be available cluster wide. We don't have to pass any options to the CLI when doing this.

The simplest way to create sealed secrets is with kubeseal. Install the binary (it's a Go bin).

Follow the docs on this. It's really easy. When done, commit the files.

```powershell
Get-Content [the secret] | kubeseal -o yaml | Out-File [the sealed secret name] -Encoding utf8
```

```bash
cat [the secret] | kubeseal -o yaml > [the sealed secret name]
```

## Rolling down sealed secrets
The controller uses a cert to get the private key for decoding secrets (public is used to sign). This rotates every 30 days by default. In order to make sure we don't lose access to certs, pull the secrets before killing the controller

```bash
kubectl get secrets -n kube-system -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > sealed-secrets-keys.yaml
```

Take this file when doing the roll down as new keys will pop into here. When we spin up again, we can just apply this secret to put the keys back in. We can then apply the sealed secrets and they'll just work. Of course, this is imperfect as we'll end up with lots of secrets for each cert. A better solution is to recreate each secret and reseal with the latest key and only back that one up.

## Troubleshooting

check the CLI can communicate with the cluster controller with `kubeseal --fetch-cert`. If all is good, you will get the cert for the cluster added to your keychain. We need this so that kubeseal creates secrets only the cluster can decrypt.