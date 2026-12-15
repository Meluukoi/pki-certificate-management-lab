# Selected lab evidence

December 11, 2026. Original screenshot pixels preserved except for targeted opaque masking of the personal Windows username in the OpenSSL screenshot. Filenames identify milestones, not continuous sequence numbers. Only substantive evidence is included.

| Screenshot | What it demonstrates |
|---|---|
| [03-PKI01-Domain-Join.png](screenshots/03-PKI01-Domain-Join.png) | Domain membership verified. |
| [05a-Enterprise-CA-Deployment-Error.png](screenshots/05a-Enterprise-CA-Deployment-Error.png) | Deployment failed with ERROR_DS_RANGE_CONSTRAINT under the local administrator. |
| [05-Enterprise-Root-CA-Deployment.png](screenshots/05-Enterprise-Root-CA-Deployment.png) | Enterprise Root CA installation returned ErrorId 0. |
| [06-Certificate-Authority-Validation.png](screenshots/06-Certificate-Authority-Validation.png) | CertSvc running; CA request interface responding. |
| [07b-Group-Policy-Refresh-Troubleshooting.png](screenshots/07b-Group-Policy-Refresh-Troubleshooting.png) | Policy update succeeded but the name-based certificate lookup failed. |
| [07-Client-Root-CA-Trust.png](screenshots/07-Client-Root-CA-Trust.png) | Root certificate confirmed in LocalMachine Root store. |
| [09-User-Certificate-Properties.png](screenshots/09-User-Certificate-Properties.png) | User certificate identity, validity, usage and private-key association. |
| [10-Certificate-Trust-Chain-Validation.png](screenshots/10-Certificate-Trust-Chain-Validation.png) | User certificate chain reported OK. |
| [11-CA-Issued-Certificate-Records.png](screenshots/11-CA-Issued-Certificate-Records.png) | CA database shows test user and domain controller issuance. |
| [12-Certificate-Revocation.png](screenshots/12-Certificate-Revocation.png) | Test certificate revoked for simulated key compromise. |
| [13-CRL-Publication.png](screenshots/13-CRL-Publication.png) | CRL publication completed. |
| [14b-Revocation-Check-CRL-Timestamps.png](screenshots/14b-Revocation-Check-CRL-Timestamps.png) | CRL ThisUpdate timestamps predate revocation. |
| [14a-Revocation-Check-Stale-CRL.png](screenshots/14a-Revocation-Check-Stale-CRL.png) | Initial client revocation check incorrectly passed. |
| [14-Client-Revocation-Validation.png](screenshots/14-Client-Revocation-Validation.png) | Client detected CRYPT_E_REVOKED after clearing cached CRLs. |
| [16-Certificate-Key-Comparison.png](screenshots/16-Certificate-Key-Comparison.png) | Replacement user certificate uses a different public key. |
| [17-Replacement-Certificate-Validation.png](screenshots/17-Replacement-Certificate-Validation.png) | Replacement user certificate passes revocation check. |
| [18-Web-Server-Enrollment-Permission-Denied.png](screenshots/18-Web-Server-Enrollment-Permission-Denied.png) | Default Web Server template unavailable due to permissions. |
| [19-Web-Server-Template-Enrollment-Permissions.png](screenshots/19-Web-Server-Template-Enrollment-Permissions.png) | Custom template grants workstation Read and Enroll. |
| [20-Web-Server-Template-Subject-Configuration.png](screenshots/20-Web-Server-Template-Subject-Configuration.png) | AD-derived identity and DNS SAN configured. |
| [21-Web-Server-Template-Cryptography.png](screenshots/21-Web-Server-Template-Cryptography.png) | RSA 2048 minimum, SHA256 request hash, software KSP. |
| [22-Web-Server-Template-Private-Key-Protection.png](screenshots/22-Web-Server-Template-Private-Key-Protection.png) | Private key export and same-key renewal disabled. |
| [24-Custom-Web-Server-Template-Published.png](screenshots/24-Custom-Web-Server-Template-Published.png) | Custom Server Authentication template published. |
| [25-Web-Server-Certificate-Enrollment.png](screenshots/25-Web-Server-Certificate-Enrollment.png) | Custom template enrollment succeeded. |
| [26-IIS-HTTPS-Binding.png](screenshots/26-IIS-HTTPS-Binding.png) | HTTPS binding configuration before saving; subsequent browser test confirms operation. |
| [28-Browser-TLS-Certificate-Verification.png](screenshots/28-Browser-TLS-Certificate-Verification.png) | Original TLS certificate displayed by browser on HTTPS site. |
| [30-Renewed-Certificate-Properties.png](screenshots/30-Renewed-Certificate-Properties.png) | Renewed machine certificate with private key and new thumbprint. |
| [31-Post-Renewal-HTTPS-Validation.png](screenshots/31-Post-Renewal-HTTPS-Validation.png) | Browser presents renewed certificate; public key fingerprint differs from original. |
| [32-OpenSSL-Certificate-Validation.png](screenshots/32-OpenSSL-Certificate-Validation.png) | Offline OpenSSL verification OK; hostname, SAN, EKU and SHA256 fingerprint inspected. |

The images contain synthetic lab identities, private lab DNS names and certificate identifiers. They do not contain passwords or private key material. No certificate files, VM disks or exported secrets are included.
