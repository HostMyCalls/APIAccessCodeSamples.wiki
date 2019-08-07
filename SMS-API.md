SMS API
Before sending any requests to our APIs make sure to check our authentication guide at 
https://github.com/HostMyCalls/APIAccessCodeSamples/wiki/OpenId-Server-Access

This API lets you send receive SMS and MMS messages, and resides at: sms.hostmycalls.com	

**Methods**: Get,Post.
**GET**
Gets messages sent or received by the requesting client. If a datetime type parameter is supplied, only messages inserted after that date will be returned, otherwise messages since the clients last invocation of this method will be returned
**POST**
Sends a message to a destination number from a number supplied, if the sender number is one of the client's numbers. (/from/to/message)




