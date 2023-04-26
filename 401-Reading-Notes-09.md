## Name the three main components which make up PKI.

The three main components of PKI are:

Certificate Authority (CA): A trusted third-party entity that issues digital certificates and vouches for the authenticity of the certificate holder's identity.

Registration Authority (RA): An organization that verifies the identity of certificate applicants and forwards the information to the CA for issuance of the digital certificate.

Digital Certificates: An electronic document that verifies the identity of the certificate holder and contains the holder's public key and other identifying information.

## How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.

PKI plays a crucial role in securing the communication between a web browser and a web server by using digital certificates. When a user visits a website using HTTPS, the web server presents its digital certificate to the user's browser, which contains its public key. The browser then uses the public key to encrypt data that is sent to the web server. PKI ensures that the digital certificate presented by the web server is authentic and that the browser can trust that it is communicating with the intended web server.

## What is the main weakness of the PKI architecture?

The main weakness of the PKI architecture is the reliance on the trustworthiness of Certificate Authorities. If a CA is compromised, it could issue fraudulent certificates that can be used to intercept and decrypt secure communication. Another weakness is the reliance on private key security, as a compromised private key can also lead to the compromise of the encrypted communication. Additionally, the revocation of compromised certificates may not be immediate, leaving users vulnerable to attacks.