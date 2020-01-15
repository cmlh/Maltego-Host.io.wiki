# Maltego integrated with Host.io
## Supported API Endpoints
All Host.io endpoints are supported that integrate with [Maltego] entities and includes the following:
1. [Web](https://host.io/docs)
1. [IPv4 Address](https://host.io/docs#apidomainsfieldvalue)
1. [Domain](https://host.io/docs#apidomainsfieldvalue)

# Maltego
## Installation

The **Maltego Transform Hub is the preferred installation method** for end users with Maltego clients from [v3.6 "Chlorine" release](http://maltego.blogspot.com.au/2015/02/calling-all-transform-writers-and.html) and onwards, i.e. v4.1 "m4", "CE" (Community Edition), "Classic" and "XL".

End users with Maltego clients prior to the [v3.6 "Chlorine" release](http://maltego.blogspot.com.au/2015/02/calling-all-transform-writers-and.html), i.e. v3.3 "Radium", v3.4 "Tungsten" and v.3.5 "Carbon" are **no longer supported** due to the rotation of the X.509 Certificate in these versions [of the Maltego clients].
 
#### Maltego Transform Setting

##### IPInfo API Token

###### Upon Installation
A IPInfo API Token is obtained during sign up to the [Host.IO](https://host.io/signup)

The IPInfo API Token is then entered into respective field of the Maltego "_FullContact_" dialog box:

![m4 Transform Setting](https://raw.githubusercontent.com/cmlh/Maltego-HostIO/gh-pages/images/Transform_Setting-API_Key.PNG)

## Maltego Configuration

### Maltego Transforms
All Host.IO endpoints are supported that are applicable to Maltego Entities and include the following:

1. From "_Web Site_" `maltego.WebSite` To [`Metadata`](https://host.io/docs)
1. From "_Domain_" `maltego.Domain` To [`Redirects`](https://host.io/docs#apidomainsfieldvalue)
1. From "_Domain_" `maltego.Domain` To [`Backlinks`](https://host.io/docs#apidomainsfieldvalue)
1. From "_IPv4 Address_" `maltego.IPv4Address` To [`Domains`](https://host.io/docs#apidomainsfieldvalue)
