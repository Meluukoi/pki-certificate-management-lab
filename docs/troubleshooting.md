# Troubleshooting cases

## 1. Enterprise CA configuration failed

**Symptom:** `Install-AdcsCertificationAuthority` returned `0x80072082 ERROR_DS_RANGE_CONSTRAINT` during SetCAProperties under `PKI01\Administrator`.

**Investigation:** `whoami` identified local Administrator. Signed in with `CORP\Administrator`; `whoami /groups` confirmed enabled Domain Admins and Enterprise Admins memberships. Retried the same configuration successfully (`ErrorId 0`), then confirmed service and request interface health.

**Conclusion:** Correcting the administrative context resolved the observed failure. Missing directory permissions are a likely explanation, not an independently isolated underlying cause of that error code.

## 2. Root CA certificate lookup failed

**Symptom:** `certutil -store Root "CORP-LAB-CA"` returned `NTE_NOT_FOUND`, even after policy refresh.

**Investigation:** AD certification authority object contained `cACertificate`. A standard user received Access Denied triggering computer auto-enrollment; an elevated session completed `certutil -pulse`. A direct PowerShell search of `Cert:\LocalMachine\Root` found the CA certificate. No manual root import was performed.

**Conclusion:** Client trust was established. We did not isolate whether the earlier result reflected timing, name matching, or both. The successful direct store inspection and subsequent enrollment are the evidence.

## 3. Revoked certificate initially passed validation

**Symptom:** CA database showed test user request 3 revoked at 2:01 PM, but `certutil -verify -urlfetch` reported a passed leaf revocation check after CRL publication.

**Investigation:** Base and delta CRL timestamps in output were 1:04 PM, before revocation. Cleared current user's cached CRLs using `certutil -urlcache CRL delete` and repeated the check.

**Result:** `CRYPT_E_REVOKED (0x80092010)`, Reason=1. A fresh certificate was issued, verified to use different public key material, and passed the revocation check. Stale cached revocation information is strongly supported as the cause by the timestamps and successful retry.

## 4. Web Server enrollment unavailable

**Symptom:** Computer certificate enrollment wizard showed default Web Server template unavailable due to permissions.

**Resolution:** Created a custom server authentication template with AD-derived identity, DNS SAN and limited enrollment. Removed Authenticated Users Enroll on the duplicate while retaining Read, granted WIN11-01 Read and Enroll, and retained administrative ACLs. Published the template and confirmed successful enrollment. Did not modify the default template.

## 5. Renewed certificate not yet bound to IIS

**Symptom:** Machine certificate renewal succeeded, but `netsh http show sslcert` still showed the original certificate hash.

The following are relevant excerpts from the supplied console output, not screenshot reconstructions:

```text
Before binding update:
IP:port            : 0.0.0.0:443
Certificate Hash   : a5c7397523f97856e452685923c06ed8162733ee
Certificate Store Name : My

After binding update:
IP:port            : 0.0.0.0:443
Certificate Hash   : ee90aa6f4f6c899ae5d8b2048f2634c45463b6e7
Certificate Store Name : MY
```

**Resolution:** Used the WebAdministration binding method `AddSslCertificate` with the renewed thumbprint, verified the binding, and opened the website in a fresh browser session. The renewed certificate's issuance time was 3:08:11 PM instead of 2:58:01 PM on the original; browser public-key fingerprints also changed. The website worked after rotation. Continuous availability during the change was not measured.
