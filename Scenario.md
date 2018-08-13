The purpose of this scenario is to walk through a sample attack, so you can understand the vectors and opportunities alongside intended usage. 

## _It's Tax Time. _ (Cloud)

In the below example, a tax software (e.g Turbotax) is interfacing with $bank in order to obtain tax records for a particular client in order to generate their tax statement for the 2018 Financial Year. 

Take note of the XML version declaration & custom OFX headers in the request. This is specific to the 2.2 implementation. Older implementations (if found) will use a different header, you'll have to update/change to meet whatever spec your target is. 


The user populates a form on the Turbo Tax website that looks as such:
![](https://i.imgur.com/DNxLgAW.jpg)

The user then slects the FI they wish to import data from/to.
They then attempt to sign in:

![](https://imgur.com/TQHXjSJ.jpg)

2 Factor is sometimes required, this is set by the FI, not the service provider. 
This login form is on cloud services, hosted by the client. (e.g mint). 

This makes for an attractive vector for account validators, who can abuse this functionality. 

## _It's Tax Time. _ (desktop)

If you're using desktop software, it's going to look a little different. 

Let's skip the interface there, and look at a captured request:

### Example OFX Request
In this request, you can see the authentication and the batch request happening at the same time. 
You can see that the request has no state, (DTclient is reusable/replayable). 

`POST ucl/WebProcessor?ORGFID=REDACTED HTTP/1.1 `

`Accept-Encoding: gzip,deflate `

`Content-Type: application/x-ofx `

`Content-Length: 512`

`Host: ofx.REDACTED.com `

`Connection: Keep-Alive `

`User-Agent: Apache-HttpClient/4.5.2 (Java/1.8.0_102)`
`<?xml version="1.0"?><?OFX OFXHEADER="200" VERSION="202" SECURITY="NONE" OLDFILEUID="NONE" NEWFILEUID="NONE"?> `

`<OFX><SIGNONMSGSRQV1> `

`<SONRQ> `

`<DTCLIENT>EXAMPLED_TCLIENTNUMBER</DTCLIENT> `

`<USERID>EXAMPLE_USERID</USERID> `

`<USERPASS>EXAMPLE_PASS</USERPASS> `

`<LANGUAGE>ENG</LANGUAGE> `

`<APPID>EXAMPLE_APPID</APPID> `

`<APPVER>2018</APPVER> `

`</SONRQ> `

`</SIGNONMSGSRQV1> `

`<TAX1099MSGSRQV1> `

`<TAX1099TRNRQ> `

`<TRNUID>0</TRNUID> `

`<TAX1099RQ> `

`<TAXYEAR>2016</TAXYEAR> `

`</TAX1099RQ> `

`</TAX1099TRNRQ> `

`</TAX1099MSGSRQV1> `

`</OFX>`

### Example Response

`HTTP/1.1 200 OK`

`Content-Length: 29559`

`Content-Type: application/x-ofx`

`Expires: Thu, 01 Jan 1970 00:00:01 GMT`

`Server: Microsoft-IIS/7.5`

`X-ORACLE-DMS-ECID: REDACTED`

`X-ORACLE-DMS-RID: 0`

`Set-Cookie: SESSID=REDACTED; path=/; secure; HttpOnly`

`X-Powered-By: ASP.NET`

`Date: REDACTED`
 
`<?xml version="1.0"?><?OFX OFXHEADER="200" VERSION="202" SECURITY="NONE" OLDFILEUID="NONE" NEWFILEUID="NONE"?>`

`<OFX> <SIGNONMSGSRSV1> <SONRS> <STATUS> <CODE>0</CODE> <SEVERITY>INFO</SEVERITY> </STATUS> `
`<DTSERVER>REDACTED</DTSERVER> <LANGUAGE>ENG</LANGUAGE> <SESSCOOKIE>REDACTED</SESSCOOKIE> `
`</SONRS> </SIGNONMSGSRSV1> <TAX1099MSGSRSV1> <TAX1099TRNRS> <TRNUID>0</TRNUID> <STATUS> <CODE>0</CODE>`
 `<SEVERITY>INFO</SEVERITY> </STATUS> <TAX1099RS> <ACCTNUM>REDACTED</ACCTNUM> <RECID>0</RECID> <TAX1099INT_V100> `
`<SRVRTID>REDACTED</SRVRTID> <TAXYEAR>2018</TAXYEAR> <INTINCOME>1.0800</INTINCOME> <PAYERADDR> `
`<PAYERNAME1>REDACTED,</PAYERNAME1> <PAYERNAME2>REDACTED</PAYERNAME2> `
`<ADDR1>REDACTED</ADDR1>`

`...SNIPPED...`

 `<PAYERNAME1>REDACTED,</PAYERNAME1> `
           `<PAYERNAME2>REDACTED</PAYERNAME2>     `
       `<ADDR1>REDACTED</ADDR1>     `
       `<CITY>REDACTED</CITY>            <STATE>REDACTED</STATE>      `
      `<POSTALCODE>REDACTED</POSTALCODE>          </PAYERADDR>          <PAYERID>REDACTED</PAYERID>       `
   `<RECID>0</RECID>          <RECACCT>REDACTED</RECACCT>        </TAX1099B_V100>      </TAX1099RS>  `
  `</TAX1099TRNRS>  </TAX1099MSGSRSV1></OFX>`


### Issues

Stand out issues are replay attacks, password theft and brute-force / account validation.
The standard actually provides some protection and guidance for this, but it is rarely, if ever implemented. This author has never seen it implemented. 

The OFXSEC element defines the type of application-level security required for the message set. It can have one of the following values, which also are used in the SECURITY element of the OFX headers:

These are represented as either '`<OFXSEC>TYPE1`' OR `<OFXSEC>NONE`'.

The goal of the Type 1 protocol is to protect the user password all the way to the destination OFX server. In the absence of client certificates, this password is the primary vehicle for client authentication and is therefore worthy of special consideration.

 
In order to prevent replay attacks under this sceheme, the delivery of a TYPE 1 profile also requires the introduction of random data into the process. The client asks for the random data with a challenge request. The server sends it, along with the TYPE 1 certificate in the challenge response. 

This is then used in the encryption process thereby assuring the server that the client response is associated with this and only this interaction. 
![](https://i.imgur.com/DHfoOMH.png)
