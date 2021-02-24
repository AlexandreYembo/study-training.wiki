# Identity Server 4
## Application Architectures and Security
### Service-based applications
* WS-Secutiry (WCF)
* IP- level configuration (firewall) (request from server A will be allowed to server B)

### SAML 2.0
* Standard for exchanging authentication and authorisation data between security domains (not good for modern application, despite of it is used nowadays).
* Same Domain and undercontrol.

### Resfull / Http APIS
* API -> Web Application
* Server -> Client -> Server
* Run under different domains
* Client apps (often) require public APIs
* Applications that live on client cannot be secured (security might have to be designed on server side)
* Sending username/password is a bad idea.

### Token-based security
* Client applications send tokens representing consent, to API (grant).

### Reiventing the Wheel:
* Expiration.
* Token signing and validation.
* Token format.
* Authentication and authorisation.
Securely delivering tokens to different application types.