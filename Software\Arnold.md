# Windows Registry Entries #
Can be used to help assist in upgrading/downgrading version

## maya
M4A stashes versions in the registry.
~~~
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Uninstall\MtoA2017\DisplayVersion
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Uninstall\MtoA2018\DisplayVersion
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Uninstall\MtoA2019\DisplayVersion
~~~
## Cinema4D
Cinema4D4A the same
~~~
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\C4DtoA_R19\DisplayVersion
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\C4DtoA_R20\DisplayVersion
~~~
## 3dsMax
No idea how we ended up in wmic but here we are, a general search of MAXtoA looks like this:
`wmic product where "Name like '%MAXtoA%'" get name,version`
A specific search looks like this:
~~~
SELECT Version FROM Win32_Product where name = 'MAXtoA for 3ds Max 2018'
SELECT Version FROM Win32_Product where name = 'MAXtoA for 3ds Max 2019'
SELECT Version FROM Win32_Product where name = 'MAXtoA for 3ds Max 2020'
~~~`