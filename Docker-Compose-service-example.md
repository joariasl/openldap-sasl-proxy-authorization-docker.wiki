Replacing `<SOURCE_HOST>`, `<SOURCE_BASE>`, `<SOURCE_USER_DN>` and `<SOURCE_PASS>`.

```
version: '3.4'

services:
  ldap:
    image: jariasl/openldap-sasl-proxy-authorization-docker:v0.3.0
    ports:
      - "389:389"
    environment:
      - LDAP_DN_BASE=dc=my-domain,dc=com
      - LDAP_ORGANIZATION=Example
      - LDAP_ROOT_DN=cn=Manager,dc=my-domain,dc=com
      - LDAP_DATABASE=hdb
      - LDAP_ROOT_PW=secret
      - LDAP_SERVERS=ldap://<SOURCE_HOST>:389/
      - LDAP_SEARCH_BASE=<SOURCE_BASE>
      - LDAP_TIMEOUT=10
      - LDAP_FILTER=(sAMAccountName=%U)
      - LDAP_BIND_DN=<SOURCE_USER_DN>
      - LDAP_PASSWORD=<SOURCE_PASS>
    volumes:
      - "data:/usr/local/var/openldap-data"

volumes:
  data:
```