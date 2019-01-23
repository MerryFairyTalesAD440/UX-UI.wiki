While researching how to access our storage securely from the client side, the most lightweight, but secure, option while using Azure seemed to be Shared Access Signatures.

There are two types of Shared Access Signatures, Service SAS and Account SAS. Service SAS is only useful when you want to share access to resources in a single Azure service, while Account SAS can be used to share resources in many different services. Since my current task only dealt with accessing a blob (a single service) Service SAS seems to be the better option, but since Account SAS simply adds more features without losing any, we could easily switch to using that instead if our needs change in the future.

Service SAS URIs have some required parameters and some optional ones as well. The following list of parameters is taken from Azure documentation:

* Api version: An optional parameter that specifies the storage service version to use to execute the request.
* Service version: A required parameter that specifies the storage service version to use to authorize the request.
* Storage resource: Storage resources for which you can delegate access with a service SAS include:
  - Containers and blobs
  - File shares and files
  - Queues
  - Tables and ranges of table entities.
* Start time: This is the time at which the SAS becomes valid. The start time for a shared access signature is optional. If a start time is omitted, the SAS is effective immediately. The start time must be expressed in UTC (Coordinated Universal Time), with a special UTC designator ("Z"), for example `1994-11-05T13:15:30Z`.
* Expiry time: This is the time after which the SAS is no longer valid. Best practices recommend that you either specify an expiry time for a SAS, or associate it with a stored access policy. The expiry time must be expressed in UTC (Coordinated Universal Time), with a special UTC designator ("Z"), for example `1994-11-05T13:15:30Z`.
* Permissions: The permissions specified on the SAS indicate what operations the client can perform against the storage resource using the SAS. Available permissions differ for an account SAS and a service SAS.
* IP: An optional parameter that specifies an IP address or a range of IP addresses outside of Azure from which to accept requests.
* Protocol: An optional parameter that specifies the protocol permitted for a request. Possible values are both HTTPS and HTTP (https,http), which is the default value, or HTTPS only (https). Note that HTTP only is not a permitted value.
* Signature: The signature is constructed from the other parameters specified as part token and then encrypted. The signature is used to authorize access to the specified storage resources.

Here's also an example Service SAS URI used to access an Azure blob with the parts explained, also taken from Azure documentation:
`https://myaccount.blob.core.windows.net/sascontainer/sasblob.txt?sv=2015-04-05&st=2015-04-29T22%3A18%3A26Z&se=2015-04-30T02%3A23%3A26Z&sr=b&sp=rw&sip=168.1.5.60-168.1.5.70&spr=https&sig=Z%2FRHIX5Xcg0Mq2rqI3OlWTjEg2tYkboXr1P9ZUXDtkk%3D`

| Name | SAS portion | Description |
| --- | --- | --- |
| Blob URI | `https://myaccount.blob.core.windows.net/sascontainer/sasblob.txt` | The address of the blob. Note that using HTTPS is highly recommended. |
| Storage services version | `sv=2015-04-05` | For storage services version 2012-02-12 and later, this parameter indicates the version to use. |
| Start time | `st=2015-04-29T22%3A18%3A26Z` | Specified in UTC time. If you want the SAS to be valid immediately, omit the start time. |
| Expiry time | `se=2015-04-30T02%3A23%3A26Z` | Specified in UTC time. |
| Resource | `sr=b` | The resource is a blob. |
| Permissions | `sp=rw` | The permissions granted by the SAS include Read (r) and Write (w). |
| IP range | `sip=168.1.5.60-168.1.5.70` | The range of IP addresses from which a request will be accepted. |
| Protocol | `spr=https` | Only requests using HTTPS are permitted. |
| Signature | `sig=Z%2FRHIX5Xcg0Mq2rqI3OlWTjEg2tYkboXr1P9ZUXDtkk%3D` | Used to authorize access to the blob. The signature is an HMAC computed over a string-to-sign and key using the SHA256 algorithm, and then encoded using Base64 encoding. |


To read more in depth info on setting up Service SAS check the following links where this info is sourced from: 
* https://docs.microsoft.com/en-us/azure/storage/common/storage-dotnet-shared-access-signature-part-1
* https://docs.microsoft.com/en-us/rest/api/storageservices/Constructing-a-Service-SAS
* https://docs.microsoft.com/en-us/rest/api/storageservices/Service-SAS-Examples