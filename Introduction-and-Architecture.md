Welcome to the OFX-2.0 wiki!
This is designed to help pen testers get off the ground with pentesting OFX. An OFX services is one of the fastest 
 and easiest ways for attackers to validate accounts, scrape data or move money around. For mature banks, OFX services typically lack the sort of protections you'd expect to see around normal auth portals, such as bot/scraper detection agents and obfuscation. 

# Introduction

The Open Financial Exchange Protocol is used to assist FIs in connecting to customers in real time using Web Services, it is widely adopted - used by over 3,000 FI's, mostly in the US. 

Data is exchanged between FIs and customers with or without an intermediary. Data is formed in 2.0 + in XML and sent over normal TCP/IP & HTTP methods. 
Since many communications between FIs and customers happen with a intermediary (such as Mint, Quicken, or partner organisations) many OFX services on FI perimeters are protected by MASSL.


## Risks

Like any web protocol, typical OWASP vulnerabilities apply.
In terms of data theft or unique risks, this is dependent on if the OFX endpoint is configured to share  tax data, account data or something else. (Both, even!)

 * Great for account validators. OFX services typically don't have fancy systems in place to prevent one loading in thousands of credentials one after the other. 
 * Great for a  foot hold, OFX endpoints are very busy, and generally not closely watched.  



## Security Architecture Overview

An FI can set up any web server to implement support for OFX.  Depending on their support, this can involve direct, CGI requests and responses from a client (such as from Mint or Quicket cloud version), or from a middle ware organisation. 

### Sample

1. Client Establishes a communication channel via HTTP.
2. FI responses with any off-the-shelf web server to implement for OFX. 
3. Client Submits POST requests to the  designated URL.  
  a)the POST request identifies the data as being '`application/x-ofx`' This is also the return type. The rest of the transaction is typical HTTP 1.0 spec. Body is XML formatted. 
 b) ** The POST request can be 'batched' - meaning that it contains multiple requests in a single request. I.E Authentication and a service request can take place in one. **



## Locating
Things like GNUCash Wiki's are useful to see people talking about OFX services and where they are located. 
e.g: 
https://wiki.gnucash.org/wiki/OFX_Direct_Connect_Bank_Settings
Don't forget to enumerate lower environments, e.g ofx-dev.bank.com, ofx-uat.bank.com 



