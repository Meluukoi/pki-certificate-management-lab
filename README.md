# Enterprise PKI & Certificate Lifecycle Management Lab

**Meluukoi | Hands-on home lab | December 11, 2026**

Deployed an Active Directory-integrated Enterprise Root CA, issued and validated user and web server certificates, investigated certificate trust and revocation failures, and renewed a live IIS certificate using PowerShell. Verified the renewed certificate independently with OpenSSL.

This is an isolated, synthetic learning environment, not a production deployment or professional employment engagement.

## Architecture

```mermaid
flowchart TD
    subgraph LAB["VirtualBox Internal Network - CORPNEt"]
        DC["DC01<br/>Windows Server 2022<br/>AD DS and DNS<br/>192.168.10.10"]
        CA["PKI01<br/>Windows Server 2022<br/>Enterprise Root CA<br/>192.168.10.50"]
        CLIENT["WIN11-01<br/>Windows 11 Domain Client<br/>IIS HTTPS Endpoint"]

        DC <-->|AD integration| CA
        DC <-->|DNS and LDAP CRLs| CLIENT
        CA <-->|Certificate enrollment| CLIENT
    end

    HOST["Physical Windows PC<br/>OpenSSL Offline Verification"]
    CLIENT -.->|Public certificate export| HOST
```

The `corp.lab` domain and DC01 were reused from an existing Active Directory lab. PKI01 used only the internal network; DC01 also had a NAT adapter. WIN11-01 served as both the test workstation and IIS endpoint for convenience. The temporary shared folder was disconnected at the end.

## Results

| Milestone | Observed result |
|---|---|
| CA deployment | Enterprise Root CA `CORP-LAB-CA`, RSA 3072, SHA-256, five-year root lifetime; CertSvc running and request interface responding |
| User enrollment | Standard `pkitest` account received a one-year User certificate; trusted chain and private-key association verified |
| Revocation | Simulated key compromise, published CRL, investigated stale CRL cache, confirmed `CRYPT_E_REVOKED` on client |
| Recovery | Replacement user certificate issued, different public key verified, revocation check passed |
| Template administration | Custom AD-derived DNS identity, scoped enrollment, RSA 2048 minimum, non-exportable key and Server Authentication EKU |
| HTTPS | IIS bound to CA-issued certificate on port 443; browser displayed matching hostname and issuer |
| Renewal and rotation | Renewed with new key, identified stale IIS binding, updated binding via PowerShell and verified the renewed certificate in browser |
| OpenSSL | Converted public certificates DER to PEM, verified chain, hostname, purpose and validity, inspected SAN/EKU and fingerprint |

## Selected evidence

### CA deployment and validation
![CA request interface validation](screenshots/06-Certificate-Authority-Validation.png)

### Revocation troubleshooting and replacement
![Client detects revoked certificate](screenshots/14-Client-Revocation-Validation.png)
![Replacement key comparison](screenshots/16-Certificate-Key-Comparison.png)

### Certificate template access control
![Scoped enrollment permissions](screenshots/19-Web-Server-Template-Enrollment-Permissions.png)

### Renewed HTTPS certificate
![Browser presents renewed certificate](screenshots/31-Post-Renewal-HTTPS-Validation.png)

### Independent verification
![OpenSSL verification and inspection](screenshots/32-OpenSSL-Certificate-Validation.png)

## Documentation

- [Deployment and certificate lifecycle runbook](docs/lab-runbook.md)
- [Troubleshooting cases and verification evidence](docs/troubleshooting.md)
- [Full selected screenshot index](EVIDENCE-INDEX.md)

## Security and scope

The online single-tier CA is a lab design, not a production architecture recommendation. A production PKI requires risk-based design, protected CA keys, backup and recovery planning, monitoring, and appropriate revocation availability. This lab did not deploy an offline root, subordinate CA, OCSP responder, HSM, or automated renewal. OpenSSL verification was offline and did not perform a live handshake or CRL check; Windows provided the revocation and browser tests separately. Existing administrative template permissions were retained. The exercise simulated compromise rather than exposing a real private key. No private keys, passwords, actual certificate files or VM files are published.

## Technologies

Windows Server 2022, Windows 11, Oracle VirtualBox, Active Directory Domain Services, AD CS, Group Policy, PowerShell, certutil, MMC, IIS, HTTP.sys, OpenSSL, X.509, TLS, CRLs, RSA and SHA-256.
