OpenId Server Access

These are the steps required to authenticate through our OpenId Server:

1. Make a request to get the discovery document. 
2. Send the following data to get an openId token:
* your clientId
* your secret
* the name of the api you want to access (scope) 
* the endpoint retued in the discovery document in step 1 

If the data provided is valid, you will get a token back with the duration specifying the validity period
