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

### Reinventing the Wheel:
* Expiration.
* Token signing and validation.
* Token format.
* Authentication and authorisation.
Securely delivering tokens to different application types.

### With Identity Server 4 solve the issues of:
* A central identity provider
* A protocol that's safe for authentication and authorisation.

### Identity Provider (IDP)
* Responsibility to authenticate the user and if needed, safely provide proof of identity to an application.

### Identity and Access Management-related Tasks
* User registration and management.
* Looking out users.
* Password policies, strength and resets.
> Handle them in a central location and reuse them across applications.