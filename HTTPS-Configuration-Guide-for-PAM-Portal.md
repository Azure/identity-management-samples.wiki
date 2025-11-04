# HTTPS Configuration Guide for PAM Portal

This wiki page provides complete instructions for configuring the PAM Portal sample to use HTTPS instead of HTTP. HTTPS deployment requires coordinated changes across multiple components and proper Windows Authentication configuration.

## Overview

The PAM Portal sample defaults to HTTP configuration, but production deployments typically require HTTPS for security. This guide documents the complete migration process, including the critical components that are often missed.

### Why This Guide Exists

During community testing, several critical requirements for HTTPS were discovered that aren't documented in the original sample:

1. **Missing SPNs**: Windows Authentication over HTTPS requires specific Service Principal Names
2. **Content-Type Bug**: The API expects form-encoded data, not JSON
3. **CORS Configuration**: Cross-origin requests need additional headers for HTTPS
4. **Certificate Requirements**: Both portal and API need proper SSL certificates

## Prerequisites

### Required Components
- ✅ Valid SSL certificates for both portal and API domains
- ✅ IIS with proper bindings configured  
- ✅ Service account with appropriate permissions
- ✅ Domain environment with SPN management rights

### Certificate Requirements
- **Portal Certificate**: Must match portal hostname (e.g., `pamportal.contoso.com`)
- **API Certificate**: Must match API hostname (e.g., `pamrestapi.contoso.com`)  
- **Certificate Store**: Certificates must be in Local Machine\Personal store
- **Validity**: Certificates must not be expired and trusted by client browsers

## Configuration Steps

### Step 1: Configure Service Principal Names (SPNs) ⚠️ **CRITICAL**

SPNs are **required** for Windows Authentication over HTTPS. This is the most commonly missed step.

```powershell
# Identify your service account (account running IIS app pools)
Get-IISAppPool | Where-Object { $_.Name -match "PAM|MIM" } | Select-Object Name, @{Name="Identity";Expression={$_.ProcessModel.UserName}}

# Add SPNs for Portal (usually missing)
setspn -A "HTTP/pamportal.contoso.com" "DOMAIN\serviceaccount"
setspn -A "HTTP/pamportal" "DOMAIN\serviceaccount"

# Add SPNs for API (may already exist)
setspn -A "HTTP/pamrestapi.contoso.com" "DOMAIN\serviceaccount"  
setspn -A "HTTP/pamrestapi" "DOMAIN\serviceaccount"

# Verify SPNs are registered
setspn -L "DOMAIN\serviceaccount"
```

> **Important**: Replace `DOMAIN\serviceaccount` with your actual service account (e.g., `CONTOSO\svc_SharePoint`, or account assigned to app pool).

### Step 2: Configure IIS HTTPS Bindings

Both the Portal and API sites need HTTPS bindings on port 443.

```powershell
# Get certificate thumbprints for both portal and API
$portalCert = Get-ChildItem -Path "Cert:\LocalMachine\My" | Where-Object { 
    $_.Subject -match "pamportal.contoso.com" -or $_.Subject -match "\*.contoso.com" 
} | Select-Object -First 1

$apiCert = Get-ChildItem -Path "Cert:\LocalMachine\My" | Where-Object { 
    $_.Subject -match "pamrestapi.contoso.com" -or $_.Subject -match "\*.contoso.com" 
} | Select-Object -First 1

$portalCertThumbprint = $portalCert.Thumbprint
$apiCertThumbprint = $apiCert.Thumbprint

# Add HTTPS binding to Portal
New-IISSiteBinding -Name "PAM Portal" -BindingInformation "*:443:pamportal.contoso.com" -Protocol https -CertificateThumbprint $portalCertThumbprint

# Add HTTPS binding to API
New-IISSiteBinding -Name "MIM Privileged Access Management API" -BindingInformation "*:443:pamrestapi.contoso.com" -Protocol https -CertificateThumbprint $apiCertThumbprint
```

### Step 3: Update API CORS Configuration

**File:** `C:\Program Files\Microsoft Forefront Identity Manager\2010\Privileged Access Management REST API\web.config`

Update the CORS headers to allow HTTPS origins:

```xml
<system.webServer>
    <httpProtocol>
        <customHeaders>
            <!-- Change from HTTP to HTTPS -->
            <add name="Access-Control-Allow-Origin" value="https://pamportal.contoso.com" />
            <!-- Add additional CORS headers for HTTPS -->
            <add name="Access-Control-Allow-Methods" value="GET,POST,OPTIONS" />
            <add name="Access-Control-Allow-Headers" value="content-type" />
            <add name="Access-Control-Allow-Credentials" value="true" />
        </customHeaders>
    </httpProtocol>
</system.webServer>
```

### Step 4: Update JavaScript Configuration

**File:** `C:\Program Files\Microsoft Forefront Identity Manager\2010\Privileged Access Management Portal\scripts\utils.js`

Update the API endpoint URL to use HTTPS:

```javascript
// Change from:
pamRespApiUrl : "http://pamrestapi.contoso.com:8086/api/pamresources/"

// To:
pamRespApiUrl : "https://pamrestapi.contoso.com/api/pamresources/"
```

**Notes:**
- Remove the port number (`:8086`) when switching to HTTPS
- HTTPS uses standard port 443

### Step 5: Fix Content-Type Bug ⚠️ **CRITICAL**

**File:** `C:\Program Files\Microsoft Forefront Identity Manager\2010\Privileged Access Management Portal\scripts\pamRestApi.js`

The sample has a bug where it doesn't specify the correct content type for POST requests. Add this line:

```javascript
function createPamRequest(reqJustification, reqRoleId, reqTTL, reqTime) {
    var requestJson = { Justification: reqJustification, RoleId: reqRoleId, RequestedTTL: reqTTL, RequestedTime : reqTime };

    return $.ajax({
        url: BuildPamRestApiUrl('pamrequests'),
        type: 'POST',
        data: requestJson,
        contentType: 'application/x-www-form-urlencoded',  // ← ADD THIS LINE
        xhrFields: {
            withCredentials: true
        }
    })
}
```

> **Why This Matters**: Without the correct content-type, the API returns HTTP 406 errors because it expects form-encoded data, not JSON.

### Step 6: Restart Services

Apply configuration changes:

```powershell
# Restart application pools
Restart-WebAppPool -Name "MIMAppPool"
Restart-WebAppPool -Name "PAMRestApiAppPool"

# Wait for pools to start
Start-Sleep -Seconds 10

# Verify pools are running
Get-IISAppPool | Where-Object { $_.Name -match "PAM|MIM" } | Select-Object Name, State
```

## Testing Your Configuration

### Test 1: Portal Accessibility

```powershell
# Test HTTPS portal access
$response = Invoke-WebRequest -Uri "https://pamportal.contoso.com" -UseDefaultCredentials
Write-Host "Portal Status: $($response.StatusCode)"
```

**Expected Result:** HTTP 200 OK with no certificate warnings

### Test 2: API Connectivity

```powershell
# Test HTTPS API endpoint
$apiResponse = Invoke-RestMethod -Uri "https://pamrestapi.contoso.com/api/pamresources/pamroles" -UseDefaultCredentials
Write-Host "Retrieved $($apiResponse.Count) roles via HTTPS"
```

**Expected Result:** Role data returned without authentication errors

### Test 3: Role Activation

1. Navigate to `https://pamportal.contoso.com`
2. Log in with Windows Authentication
3. Try to activate a role
4. Check browser Network tab - should see successful POST request with HTTP 200/201

## Common Issues and Solutions

### Issue: "ErrorCode 0" in Browser Console

**Cause:** Missing SPNs for Windows Authentication over HTTPS

**Solution:**
```powershell
# Verify SPNs exist for your portal hostname
setspn -Q "HTTP/pamportal.contoso.com"

# If not found, add the SPN
setspn -A "HTTP/pamportal.contoso.com" "DOMAIN\serviceaccount"
```

### Issue: HTTP 406 Errors on Role Activation

**Cause:** Missing content-type specification in JavaScript

**Solution:** Apply the content-type fix in Step 5 above

### Issue: Mixed Content Warnings

**Cause:** JavaScript files still referencing HTTP URLs

**Solution:** 
- Check `utils.js` for HTTP API URLs
- Search for hardcoded HTTP references in all JavaScript files

### Issue: CORS Preflight Failures

**Cause:** Missing CORS headers for HTTPS

**Solution:** Ensure all CORS headers from Step 3 are present in API web.config

## Security Considerations

### Certificate Management
- Use certificates from trusted Certificate Authority for production
- Implement certificate renewal processes
- Monitor certificate expiration dates

### Network Security
- Consider using HTTP Strict Transport Security (HSTS) headers
- Implement proper firewall rules for HTTPS traffic
- Use strong cipher suites and disable weak protocols

## Deployment Checklist

### Pre-Deployment
- [ ] Valid SSL certificates obtained and installed
- [ ] SPNs configured for service account
- [ ] HTTPS bindings configured in IIS
- [ ] Firewall rules updated for port 443

### Configuration Changes
- [ ] API web.config CORS headers updated to HTTPS
- [ ] JavaScript files updated to use HTTPS URLs
- [ ] Content-type fix applied to pamRestApi.js
- [ ] Application pools restarted

### Testing
- [ ] Portal accessible via HTTPS without warnings
- [ ] API endpoints respond correctly via HTTPS
- [ ] Windows Authentication works over HTTPS
- [ ] Role activation completes successfully
- [ ] No mixed content or CORS errors in browser

## Additional Resources

- [Microsoft Documentation: Configuring SSL in IIS](https://docs.microsoft.com/en-us/iis/manage/configuring-security/how-to-set-up-ssl-on-iis)
- [Service Principal Names (SPNs) Overview](https://docs.microsoft.com/en-us/windows/win32/ad/service-principal-names)
- [CORS Configuration Reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)

---

**Note**: This guide is based on successful HTTPS migration testing in a MIM 2016 SP2 environment. The content-type bug fix and SPN requirements were discovered through community troubleshooting and should be considered for inclusion in the main sample code.

## Contributing

If you find issues with this guide or have improvements, please:
1. Test your changes in a development environment
2. Document your findings
3. Submit updates to this wiki page

This guide is maintained by the community to help others avoid common HTTPS migration pitfalls.