#CyberSecurity 

[[JWT]] attacks involve a user sending modified JWTs to the server. Typically the goal is to bypass authentication and access controls.

#### How do vulnerabilities to JWT attack arise??

It typically arises due to flawed JWT handling from the backend. Since various specification related to JWT are flexible by design it allows developers to decide many implementation details for themselves which can result in them accidentally introducing vulnerabilities even when using libraries.

These implementation flaw usually means that the signature of the JWT is not verified properly. This enables us to tamper with the values passed to the application via the token's payload. Even if the signature is robustly verified, whether it can truly be trusted relies heavily on the server's secret key remaining a secret. If this key is leaked in some way, or can be guessed or brute-forced, an attacker can generate a valid signature for any arbitrary token, compromising the entire mechanism.