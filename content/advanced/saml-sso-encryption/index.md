---
title: "FortiSOAR SAML SSO with assertion encryption"
linkTitle: "SAML SSO encryption"
weight: 60
description: "Why a FortiSOAR SSO sign-in fails with \"assertionNode is null\" once the identity provider encrypts assertions, where the evidence is, and the certificate change that fixes it."
---

FortiSOAR signs users in through a SAML identity provider (IdP). When **Assertions Encrypted** is on, the IdP
encrypts each assertion to a certificate, and FortiSOAR decrypts it with the private key of its own **Service
Provider** (SP) key pair. That SP key pair is separate from the web server certificate: `csadm certs --deploy`
changes only the web certificate. If the IdP is given the web certificate (or an old SP certificate), FortiSOAR
has no matching private key and every SSO sign-in fails.

This page shows the failure, where the evidence is, and the fix.

| What you see | Where | What it means |
|--------------|-------|---------------|
| **Unable to login using SAML** with `assertionNode` is null | FortiSOAR login page | FortiSOAR could not decrypt the assertion |
| **Assertions Encrypted** ticked | Settings > Authentication > SSO, Security Configuration | FortiSOAR rejects any assertion it cannot decrypt |
| The SP certificate and its private key | Settings > Authentication > SSO, Service Provider | The key pair FortiSOAR decrypts with |
| `encryption.nokey` in the gateway logs | `/var/log/cyops/cyops-gateway/` on the appliance | No decryption key matched the assertion |
| Two different certificate fingerprints | IdP encryption certificate vs FortiSOAR SP certificate | The IdP encrypts to a certificate FortiSOAR does not hold |

## 1. The error the user sees

The user signs in at the IdP and comes back to the FortiSOAR login page with **Unable to login using SAML**,
followed by the raw error text. Nothing on the page says that decryption failed.

![The FortiSOAR login page showing Unable to login using SAML and the assertionNode is null text](saml-login-error.png?height=600px)

## 2. Where encryption is turned on

Go to **Settings** > **Authentication** > **SSO**, and open **Security Configuration**. With **Assertions Encrypted**
ticked, FortiSOAR rejects any assertion it cannot decrypt.

![The SSO Security Configuration section with Assertions Encrypted ticked](saml-security-configuration.png?height=600px)

## 3. The key pair FortiSOAR decrypts with

The **Service Provider** section holds FortiSOAR's SP certificate and public key. The certificate and key text is
masked in these pictures; the URL fields (Entity ID, ACS URL, the two logout URLs) are shown under the placeholder
host `fortisoar.example.com`, which you replace with your own box's host. **Set Private Key** replaces the key pair. **Service Provider Metadata** > **Download**
gives the IdP the matching certificate. This is the certificate the IdP must encrypt to.

![The Service Provider section with the X509 certificate, public key, Set Private Key and metadata Download](saml-service-provider.png?height=600px)

## 4. The evidence in the logs

On the appliance, the gateway logs record the failed decryption at the time of the sign-in:

```
sudo grep -h 'encryption.nokey' /var/log/cyops/cyops-gateway/saml.log | tail -n 2
sudo grep -h 'unable to resolve a decryption key' /var/log/cyops/cyops-gateway/gateway.log | tail -n 2
```

![The gateway logs showing encryption.nokey and unable to resolve a decryption key](saml-gateway-logs.png)

## 5. Compare the two certificates

Compare the SP certificate with the certificate the IdP encrypts to. Different fingerprints confirm the cause.
The commands below run on a workstation that holds both certificates as PEM files. The subject line of the IdP
certificate is the IdP's own name, not a user's.

```
for c in fsr-sp.pem idp-encryption-cert.pem; do echo "== $c"; openssl x509 -in $c -noout -subject -fingerprint -sha256; done
```

![The SP certificate and the IdP encryption certificate with different fingerprints](saml-cert-mismatch.png)

## 6. The fix

Either give the IdP FortiSOAR's current SP certificate (download the SP metadata and load it into the IdP), or
load the certificate the IdP already uses, with its private key, into **Service Provider** > **Set Private Key**.
After that the same sign-in gets in.

![The FortiSOAR dashboard after a successful SSO sign-in](saml-sso-signed-in.png?height=600px)

The fingerprints now match:

![The SP certificate and the IdP encryption certificate with the same fingerprint](saml-cert-match.png)

When the web certificate is renewed with `csadm certs --deploy` and the SP uses the same certificate, load the
new certificate and key into the **Service Provider** section too.

{{% notice note %}}
Turning encryption off is the other way out: clear **Assertions Encrypted** in **Security Configuration** and ask
the IdP to stop encrypting assertions. Do this only if your security policy allows unencrypted assertions.
{{% /notice %}}
