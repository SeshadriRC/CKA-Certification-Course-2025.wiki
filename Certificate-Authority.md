# e-Mudhra Incident — Summary

<img width="825" height="327" alt="image" src="https://github.com/user-attachments/assets/1d4a1b00-119e-4757-88dc-65338e84fba8" />


- **HTTPS/TLS** is used to secure websites.
- pink bank will create a public key and private key using OpenSSL. public key we can expose it
- Now take the public key and take the domain, we would sign using the CSR
- The CSR is sent to a **Certificate Authority (CA)** such as Let's Encrypt, Google Trust Services, or e-Mudhra.
- The CA uses its **private key** to sign and issue the TLS certificate.
- Browsers trust specific CAs. Therefore, if a CA's private key is compromised, an attacker could potentially create a **fake certificate** for a fraudulent website.
- In the incident described, **eight e-Mudhra intermediate CA private keys** were reportedly found to be insufficiently protected and potentially recoverable through repeated iterations.
- An attacker with a compromised CA private key could create a certificate for a fake website that the browser might recognize as trusted.
- This is particularly dangerous for unfamiliar websites because users often rely on the browser's **"connection secure"** indication rather than verifying the certificate themselves.
- Browsers subsequently reviewed and addressed the affected e-Mudhra certificates.
- **For end users:** there is not much they can directly control because browser trust is managed by browsers and operating systems. The practical advice is to check the website/domain carefully and watch for other red flags.

## Key Takeaway

```text
Website
   ↓
Public Key + Private Key
   ↓
CSR
   ↓
Certificate Authority (CA)
   ↓
TLS Certificate
   ↓
Browser trusts CA
   ↓
HTTPS connection
```

The critical security point is:

> **If a trusted CA's private key is compromised, attackers may be able to create certificates that browsers trust.**