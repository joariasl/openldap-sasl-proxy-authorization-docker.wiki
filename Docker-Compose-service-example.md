Replacing `<SOURCE_HOST>`, `<SOURCE_BASE>`, `<SOURCE_USER_DN>` and `<SOURCE_PASS>`.

```
version: '3.4'

services:
  ldap:
    image: jariasl/openldap-sasl-proxy-authorization-docker:v0.2.0
    ports:
      - "389:389"
    environment:
      - LDAP_SERVERS=ldap://<SOURCE_HOST>:389/
      - LDAP_SEARCH_BASE=<SOURCE_BASE>
      - LDAP_TIMEOUT=10
      - LDAP_FILTER=(sAMAccountName=%U)
      - LDAP_BIND_DN=<SOURCE_USER_DN>
      - LDAP_PASSWORD=<SOURCE_PASS>
    volumes:
      - "conf:/usr/local/etc/openldap"
      - "data:/usr/local/var/openldap-data"

volumes:
  conf:
  data:
```