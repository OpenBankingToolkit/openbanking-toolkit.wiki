## About Message Signing
Message signing is specified by the Open Banking specifications here;  
https://openbankinguk.github.io/read-write-api-site3/v3.1.6/profiles/read-write-data-api-profile.html#message-signing-2

This functionality has been affected until June 16th by the Open Banking Waiver 007;  
https://openbanking.atlassian.net/wiki/spaces/DZ/pages/1112670669/W007

## How does the OpenBankingToolkit handle message signing? 

The OBT now expects signatures to be provided for all APIs were mandated in the Open Banking specifications. This means for most payment API calls. The Waiver 007 above became necessary because of the use of [RFC7787](https://tools.ietf.org/html/rfc7797#section-3) to allow the b64 encoded payload to be detached from the JWS in order to reduce the size of the `x-jws-signature` header. This RFC was not handled well by many of the popular JWT/S libraries and hence implementation was difficult for TPPs and ASPSPs alike. Version 3.1.4 of the Open Banking specification mandates that the b64 claim is not used in the jws header. The jws specication states that when this header is not present it's default value is `true`. Therefore from 3.1.4 onwards the x-jws-signature will always have the b64 encoded payload included in the signature. 

The OpenBankingToolkit may be configured to be compliant with all these specifications. There is a spring config setting that will turn message signing off or on. Currently this defaults to `true`.
https://github.com/OpenBankingToolkit/openbanking-reference-implementation/blob/06b9afcd669af83f75f6ede7be6a95d474e6c498/forgerock-openbanking-config/forgerock-openbanking-git-config/application.yml#L68

It's necessary to provide the RS with a jwk that may be used to sign responses with. 



