#Programming 

JSON web tokens are a standardized format for sending cryptographically signed JSON data between systems. They are most commonly used  to send "claims" about users as part of authentication, session handling and access control mechanims.

### JWT Format

A JWT contains of 3 parts: a header, a payload and a signature.

They are separated by a dot

Eg:
`eyJraWQiOiI5MTM2ZGRiMy1jYjBhLTRhMTktYTA3ZS1lYWRmNWE0NGM4YjUiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJwb3J0c3dpZ2dlciIsImV4cCI6MTY0ODAzNzE2NCwibmFtZSI6IkNhcmxvcyBNb250b3lhIiwic3ViIjoiY2FybG9zIiwicm9sZSI6ImJsb2dfYXV0aG9yIiwiZW1haWwiOiJjYXJsb3NAY2FybG9zLW1vbnRveWEubmV0IiwiaWF0IjoxNTE2MjM5MDIyfQ.SYZBPIBg2CRjXAJ8vCER0LA_ENjII1JakvNQoP-Hw6GG1zfl4JyngsZReIfqRvIAEi5L4HV0q7_9qGhQZvy9ZdxEJbwTxRs_6Lb-fZTDpW6lKYNdMyjw45_alSCZ1fypsMWz_2mTpQzil0lOtps5Ei_z7mM7M8gCwe_AGpI53JxduQOaB5HkT5gVrv9cKu9CsW5MS6ZbqYXpGyOG5ehoxqm8DL5tFYaW3lB50ELxi0KsuTKEbD0t5BCl0aCR2MBJWAbN-xeLwEenaqBiwPVvKixYleeDQiBEIylFdNNIMviKRgXiYuAvMziVPbwSgkZVHeEdF5MQP1Oe2Spac-6IfA`

The header and payload parts of the JWT are just base64url-encoded JSON objects. The header contains metadata about the token itself whereas the payload contains the actual "claims" about the user. 

Decoded payload from the token above:
`{`
    `"iss": "portswigger",`
    `"exp": 1648037164,`
    `"name": "Carlos Montoya",`
    `"sub": "carlos",`
    `"role": "blog_author",`
    `"email": "carlos@carlos-montoya.net",`
    `"iat": 1516239022`
`}`

In most cases this data can be easily read or modified by anyone with access to the token. Therefore, the security of any JWT-based mechanism is heavily reliant on the cryptographic signature.

### JWT Signature

The server that issues the token typically ==generates the signature by hashing the header and the payload==. In some cases, they also encrypt the resulting hash. 

This process involves a secret signing key (asymmetric or symmetric depending on algorithm). This mechanism provides a way for sever to verify that none of the data within the token has been tampered with.

#### JWT vs JWS vs JWE

The JWT specification is actually very limited. It only defines a format for representing information ("claims") as a JSON object that can be transferred between two parties. In practice, JWTs aren't really used as a standalone entity. The JWT spec is extended by both the JSON Web Signature (JWS) and JSON Web Encryption (JWE) specifications, which define concrete ways of actually implementing JWTs.

![[Pasted image 20260603154945.png]]



In other words, a JWT is usually either a JWS or JWE token. When people use the term "JWT", they almost always mean a JWS token. JWEs are very similar, except that the actual contents of the token are encrypted rather than just encoded.

### How is JWT used for authorization??

JWT is used for authorization not authentication, to make sure that the user that sends request to the server is the same user that is logged in.

![[Pasted image 20260731101609.png]]
![[Pasted image 20260731102814.png]]


[[JWT attacks]]