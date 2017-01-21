# General Security Considerations
This module deals with the client side encryption of credentials. The intention here is to make sure credentials exchanged between a javascript client application and a server application are so encrypted and/or signed to service the following purpose:
## Ensure the secrecy of the credential
Make sure only the target server can decrypt those information, thus preventing the leakage of credentials on the way to the server. This is the case where the credential to be sent to the server contains information that need to be kept secret. Like a password or en encryption key.
## Ensure authenticity of the credential
Avoid replay attacks. This is mostly the case when an intruder reuses the credential of the client/user without having to read the content of the credential. This particularly important in the world of single token based authentication mechanisms. The most commonly known scheme is the widely used authorization header of http requests. "Authorization: Bearer XXXXX" or "Authorization: Basic XXXXX". The credential sent with the request is a based64 encoded string. The content of the string might be clear text, signed or even encrypted. The intruder having access to this request can just send another request to the server with another request payload and the same credential string, thus gaining access to client informations.
## Why do we need to Protect the Credential
We know the first network link between the client and the server is generally ssl encrypted. Nevertheless, there is no assumption on the network topology of the server environment. Following situations are very usual:
* The ssl connection ends up at the load balancer or at the reverse proxy protecting the server environment.
* The connection between the reverse proxy and the application server is not encrypted.
* If the reverse proxy logs the request, you will generally find the user credential in the log files of the reverse proxy.
* If there is a network sniffer in the demilitarized security zone, access to the user credential is obvious.
In order to prevent hazardous leakage of the client credential, client and server application can simply agree on an encryption protocol for credential fields. It does no matter if those credential field are pass to the server through a standard form field or if their pass as part of the authorization header.

# Encryption Syntax
The lightest syntax to use for encryption with a javascript environment ist JOSE (Javascrip Object Signing and Encryption). See https://www.ietf.org/wg/concluded/jose.
This Syntax offers the most reliability for javascript applications. The base64 encoded wire format is also web safe. It is also the protocol mostly used for web based authentication methods.

# Key Exchange Protocol
## Taget Server Public Key (Protect Secret Credentials)
If we want to encrypt an information that can only be decrypted by a server, the safest way to do this is to include the a public key of the target server in the software or credential distribution process.
### Public Key in Auth Token
A authorization token produced to authenticate against a server contains a public key of the target server. This public key can be used by any client sending an encrypted credential to server to secure that credential. In this case, the field containing the (secret) credential will include a JWE encrypted version of the credential.
### Public Key in Client Software Package
If the application being distributed is not a web application, but a native App or a desktop application, the public key of the target server can be included into the distributed package.
## Client Signature Public Key (Prevent Reuse of Leaked Credentials)
In most cases, there is even no need to protect the content of the credential. But we want to make sure that credential in used in only accepted when it comes from the legitimated client. In this case, one of the most obvious protocol ist the first client protocol.
### First Client Protocol
The first client protocol presumes that the first user of an authorization token is the legitimated owner of that token. Each request sent to the server contains:
1. a signed credential
2. the signing key
3. a timestamp
4. a nonce
The server side work load looks like:

1. The server always keeps the last version of the "client signed credential" in his memory for at least the duration of the validity of the original credential.
  1. The request ha the following format <token, publickey, nonce, publickeySIgned(nonce, token), request_timestamp>
    1. This can be easily mapped into a json web token (JWS).
  2. Data format of the cache entry looks like <hash(token)={publickey, hash(publicKeySigned(nonce, token, request timestamp)), token_expiration, request_timestamp,>.
    1. The hash(token) is use as the storage key. This value stays constant for the duration of the token.
    2. The token is used to service the purpose
    3. hash(publicKeySigned(nonce, token) always comes from the server
    4. token_expiration is extracted from the token and used to make sure the cache entry can be discarded at token expiration.
    5. The request timestamp is used to make sure the request has just been generated by the client. A request older than <REQUEST_TTL> will be refused by the server.
 3. In a clustered environment, the server will have to distribute the those records on all nodes of the cluster.

1. For each subsequent request, 
 1. The server checks the validity of the request_timestamp
 2. the server looks up the last value of the token sent using the storage key : hash(token).
 3. If there is no value, the one received is considered the first value.
 4. if there is any value in the cache, the public key of that credential is taken from the cache entry and used to verify the authenticity of the request.
 5. If the request_timestamp is older than the timestamp of the entry currently stored in the cache, the request is rejected.
 6. The last request is stored in the cache and replaces the older entry.
With this protocol, we try to guaranty that a credential leaked on the request path can not be replay to 1. 1. impersonate the user.

### SSL Token Binding
The SSL Token Binding Protocol is being defined to service this purpose See https://tools.ietf.org/html/draft-popov-token-binding-00/. When done, this feature of web browser will provide a leaner and more robust alternative to the first client protocol.

# Disclaimer
Javascript encryption is still in the development phase and can only provide a limited protection. Intruders with enough energy will find a way to modify the code of the javascript encryption software, that is generally downloaded from the server. 
## WebCryptoAPI
The WebCryptoAPI initiative is working on providing native encryption routine to web client and make the client side encryption rely on more robust foundation. The following slide show the state of adoption of the Web CryptoAPI.
![Web Crypto API](https://github.com/adorsys/secure-key-storage/blob/master/images/webCryptoAPI.png)