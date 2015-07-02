# QND OMS Management Pack quick start guide

Version 1.0.0.43  
More info and comments on http://nocentdocent.wordpress.com

## Configuration 

Quick step by step configuration:  
1. Add the proper management servers to the pool "QND OMS Monitoring Pool", the included serves must have Internet connectivity. In current release proxy configuration is not implemented.  
2. Create a folder (by default C:\QND) on each pool member and add an XML file (by default AADTenants.xml) to define the monitored Azure Active Directory Tenants. The format must adhere to the following:  
      <Tenants>
      <Tenant Name='prelabs.onmicrosoft.com' DisplayName='Progel Labs'/>
      <Tenant Name='progelazureclioutlook.onmicrosoft.com' DisplayName='Progel Clienti' />
      </Tenants>  

