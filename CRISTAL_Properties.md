
| Property | Description | Example value |
|----------|-------------|---------------|
| LDAP.host <br> LDAP.port | The hostname and port of the server running the OpenLDAP instance | cristal2.cern.ch <br> 389 |
| LDAP.user <br> LDAP.password | Connection parameters for the server to log in as the root user |	cn=Manager,o=cern,c=ch <br> password |
| LDAP.GlobalPath | The DN of the top level node on the LDAP server | o=cern,c=ch | 
| LDAP.RootPath | The LDAP DN of the root for all Cristal centres | cn=Cristal | 
| LDAP.LocalPath | The root DN of this particular Local Centre | cn=dev | 
| LDAP.useOldProps | Used to connect to servers running Cristal 2.1 or below, which use a different LDAP property structure. | false | 