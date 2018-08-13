The purpose of this scenario is to walk through a sample attack, so you can understand the vectors and opportunities alongside intended usage. 

_It's Tax Time. _

In the below example, a tax software (e.g Turbotax) is interfacing with $bank in order to obtain tax records for a particular client in order to generate their tax statement for the 2018 Financial Year. 

Take note of the XML version declaration & custom OFX headers in the request. This is specific to the 2.2 implementation. Older implementations (if found) will use a different header, you'll have to update/change to meet whatever spec your target is. 


The user populates a form on the Turbo Tax website that looks as such:
![](https://imgur.com/DNxLgAW)

The user then slects the FI they wish to import data from/to.
They then attempt to sign in:

![](https://imgur.com/TQHXjSJ)

2 Factor is sometimes required, this is set by the FI, not the service provider. 
