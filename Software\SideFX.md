#### Environment Variables
##### Houdini
* HOUDINI_LMINFO_VERBOSE
  * set warning level for license expiry
    * **0**: No warning    **1**(default): warning in terminal      **2**: graphical warning      **3**: warning in terminal and graphical

#### Licensing on Windows
`reg add "hklm\software\Side Effects Software\Houdini" /v LicenseServer /t reg_sz /d SERVER /f`

`hserver -S SERVER`

```
net stop HoudiniServer
sc start HoudiniServer
net stop HoudiniLicenseServer
sc start HoudiniLicenseServer
```