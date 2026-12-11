# Lab runbook

Commands below reproduce the major steps from the lab. Use an isolated test domain and authorized accounts. Adapt addresses, hostnames and thumbprints to your own environment. Run each command separately. Do not apply this configuration to production without a reviewed design.

## 1. Infrastructure and domain join

Created PKI01 with Windows Server 2022 Standard Evaluation (Desktop Experience), 4 GB RAM, 2 vCPUs and a dynamically allocated 50 GB disk. Attached to VirtualBox internal network `CORPNEt`. DC01 already provided AD DS and DNS for `corp.lab`.

On PKI01, elevated Windows PowerShell:

```powershell
Rename-Computer -NewName PKI01 -Restart
# After reboot; ensure the selected address is unused.
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 192.168.10.50 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 192.168.10.10
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.corp.lab
Add-Computer -DomainName corp.lab -Credential (Get-Credential) -Restart
```

After restart:

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Name, Domain, PartOfDomain
```

## 2. Enterprise CA

Install the role. Sign in with the authorized domain account, elevate PowerShell, and confirm the deployment privileges before configuring the CA. In this lab the domain Administrator was a member of both Domain Admins and Enterprise Admins.

```powershell
Install-WindowsFeature -Name ADCS-Cert-Authority -IncludeManagementTools
whoami
whoami /groups | findstr /i /c:"Enterprise Admins" /c:"Domain Admins"
Install-AdcsCertificationAuthority -CAType EnterpriseRootCA -CACommonName "CORP-LAB-CA" -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 3072 -HashAlgorithmName SHA256 -ValidityPeriod Years -ValidityPeriodUnits 5
Get-Service CertSvc
certutil -config "PKI01\CORP-LAB-CA" -ping
```

## 3. Trust and user enrollment

On DC01, verified AD publication using a read-only query:

```powershell
Get-ADObject -SearchBase "CN=Certification Authorities,CN=Public Key Services,CN=Services,CN=Configuration,DC=corp,DC=lab" -LDAPFilter "(objectClass=certificationAuthority)" -Properties cACertificate | Select-Object Name,@{Name="CertificatePresent";Expression={[bool]$_.cACertificate}}
```

Created a dedicated standard domain test user `pkitest` without modifying existing employee accounts. On WIN11-01, used elevated `gpupdate /force` and `certutil -pulse`, then directly inspected the machine root store:

```powershell
Get-ChildItem Cert:\LocalMachine\Root | Where-Object {$_.Subject -like "*CORP-LAB-CA*"} | Select-Object Subject,Issuer,NotAfter,Thumbprint
```

Signed in as the standard test user, ran `certmgr.msc`, then Personal > All Tasks > Request New Certificate > Active Directory Enrollment Policy > User. Inspected General and Certification Path; the certificate reported OK. On the CA, `certsrv.msc` > Issued Certificates showed the user and domain controller records.

## 4. Revocation and recovery

In the CA console, revoked only request ID 3 (`CORP\pkitest`) with Key Compromise as a simulated reason. Left the domain controller certificate untouched. Published CRL on PKI01:

```powershell
certutil -crl
```

On WIN11-01 as the test user, identified the original certificate and exported only the public certificate:

```powershell
Get-ChildItem Cert:\CurrentUser\My | Format-List Subject,Issuer,Thumbprint,SerialNumber
$old = Get-Item "Cert:\CurrentUser\My\<original-user-thumbprint>"
Export-Certificate -Cert $old -FilePath "$env:TEMP\pkitest.cer"
certutil -verify -urlfetch "$env:TEMP\pkitest.cer"
```

The first check passed using older CRL data. Cleared the current user's cached CRLs and retried:

```powershell
certutil -urlcache CRL delete
certutil -verify -urlfetch "$env:TEMP\pkitest.cer"
```

Observed `CRYPT_E_REVOKED (0x80092010)`, Reason=1. Requested a fresh User certificate in the current-user enrollment wizard, retained the revoked certificate for comparison, then compared public keys:

```powershell
Get-ChildItem Cert:\CurrentUser\My | Select-Object Thumbprint,SerialNumber,NotBefore,@{Name="SameKeyAsRevoked";Expression={$_.GetPublicKeyString() -eq $old.GetPublicKeyString()}} | Format-List
$new = Get-Item "Cert:\CurrentUser\My\<replacement-user-thumbprint>"
Export-Certificate -Cert $new -FilePath "$env:TEMP\pkitest-replacement.cer"
certutil -verify -urlfetch "$env:TEMP\pkitest-replacement.cer"
```

Replacement key differed and revocation check passed. No real key compromise occurred.

## 5. IIS and custom server template

On WIN11-01, elevated Windows PowerShell:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName IIS-WebServerRole,IIS-WebServer,IIS-ManagementConsole -All -NoRestart
Get-Service W3SVC
```

Verified `http://localhost`. In `certlm.msc`, the default Web Server template was unavailable due to permissions. On PKI01, duplicated Web Server in `certtmpl.msc` and configured:

| Field | Value |
|---|---|
| Display / internal name | CORP Lab Web Server / CORPLabWebServer |
| Compatibility | Server 2016 CA / Windows 10 or Server 2016 recipient (selected compatibility targets) |
| Lifetime / renewal window | 1 year / 6 weeks |
| Permissions | Authenticated Users Read only; WIN11-01$ Read + Enroll, no Autoenroll; existing admin ACLs retained |
| Subject | Build from AD, common name, DNS SAN |
| Cryptography | RSA 2048 minimum, SHA256 request hash, Microsoft Software Key Storage Provider |
| Request handling | Signature and encryption, no export, no archive, no same-key renewal |
| Application policy | Server Authentication (1.3.6.1.5.5.7.3.1) |

Published via CA console > Certificate Templates > New > Certificate Template to Issue. On WIN11-01, enrolled the custom template in the Local Computer Personal store. Opened IIS Manager via full path because `inetmgr` was not recognized by PowerShell:

```powershell
& "$env:windir\System32\inetsrv\InetMgr.exe"
```

Default Web Site > Bindings > Add HTTPS, all unassigned, port 443, `win11-01.corp.lab`, selected the issued machine certificate. SNI off for this one-site lab. Browser verified the site and certificate issuer. HTTP was not disabled; this was not an HTTPS-only hardening exercise.

## 6. Renewal and rotation

In `certlm.msc`, selected the web certificate > All Tasks > Renew Certificate with New Key. This manual test occurred before the normal renewal window. Enumerated the renewed certificate, then found the existing HTTP.sys binding still referenced the original thumbprint.

```powershell
Get-ChildItem Cert:\LocalMachine\My | Where-Object {$_.Issuer -like "*CORP-LAB-CA*"} | Sort-Object NotBefore -Descending | Format-List Subject,Thumbprint,SerialNumber,NotBefore,NotAfter,HasPrivateKey
netsh http show sslcert
Import-Module WebAdministration
(Get-WebBinding -Name "Default Web Site" -Protocol https -Port 443).AddSslCertificate("<renewed-server-thumbprint>","My")
netsh http show sslcert
```

Verified the renewed certificate in a new Edge InPrivate session. The original and renewed browser public-key fingerprints differ, confirming new key material. Did not manually delete or revoke the original server certificate.

## 7. OpenSSL verification

Exported only public root and renewed server certificates from the machine stores to a temporary VirtualBox share. Used existing Git for Windows OpenSSL on the physical PC. No CA certificate was imported into the physical PC trust store.

```powershell
$openssl = "$env:ProgramFiles\Git\usr\bin\openssl.exe"
& $openssl x509 -inform DER -in "D:\PKI-Transfer\CORP-LAB-CA.cer" -out "D:\PKI-Transfer\CORP-LAB-CA.pem"
& $openssl x509 -inform DER -in "D:\PKI-Transfer\WIN11-01.cer" -out "D:\PKI-Transfer\WIN11-01.pem"
& $openssl verify -CAfile "D:\PKI-Transfer\CORP-LAB-CA.pem" -purpose sslserver -verify_hostname win11-01.corp.lab "D:\PKI-Transfer\WIN11-01.pem"
& $openssl x509 -in "D:\PKI-Transfer\WIN11-01.pem" -noout -subject -issuer -dates -fingerprint -sha256 -ext subjectAltName,extendedKeyUsage
```

Observed `WIN11-01.pem: OK`, TLS Web Server Authentication EKU, matching DNS SAN and same SHA256 fingerprint as the renewed browser certificate. This was offline verification without CRL flags. Disconnected the temporary shared folder after use.
