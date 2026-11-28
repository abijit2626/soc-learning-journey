# Glossary

## Networking
- **DNS:** finds the IP address for a domain name. Normal lookups use UDP 53; it can also use TCP 53.
- **TCP:** gives reliable, ordered delivery. Handshake: SYN, SYN-ACK, ACK.
- **UDP:** sends separate datagrams without guaranteed delivery.
- **TLS:** encrypts the connection and uses a certificate to check the server.
- **Certificate checks:** trusted issuer, valid dates, right name. A valid certificate does not prove a site is honest.
- **RST:** resets a connection; in reply to a SYN, the attempt is refused. The log alone may not show why.
- **Repeated SYN, no reply shown:** cause unknown.
- **Port 443:** usual port for HTTPS. **Port 3389:** commonly Remote Desktop.

## Investigating
- **Why it matters:** the problem, then its effect or possible risk.
- **Source, path, destination:** three places to check.
- **False positive:** a warning for harmless activity.
- **False negative:** no warning for bad activity.
- **Lookalike domain:** resembles an official name but is a different domain; that alone does not prove it is malicious.

## Windows sign-ins
- **4624:** successful sign-in (not always a person). **4625:** failed sign-in.
- **Logon types:** 2 interactive, 3 network, 5 service, 10 remote interactive.
