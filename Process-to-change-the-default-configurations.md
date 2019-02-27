Note: For v0.2.0 or less. From v0.3.0 the initial database is configured from the entrypoint.

1. Execute the commands inside the running container
```
docker exec -it <container> /bin/bash
```

2. Configure environment variables with the new configuration
```
LDAP_DN_BASE='dc=example-domain,dc=new'
LDAP_ORGANIZATION='New Organization'
LDAP_ROOT_DN='cn=Manager,dc=example-domain,dc=new'
LDAP_DATABASE='hdb'
LDAP_ROOT_PW='<NEW_PASSWORD>'
```

3. Delete old database
```
ldapdelete -x -h localhost -D "cn=Manager,dc=my-domain,dc=com" -w "secret" "dc=my-domain,dc=com"
```

4. Configure the creation file of the new database
```
sed -i -E 's/^(dn:[[:blank:]]*).*/\1'"$LDAP_DN_BASE"'/' /usr/local/etc/openldap/create.ldif \
  && sed -i -E 's/^(o:[[:blank:]]*).*/\1'"$LDAP_ORGANIZATION"'/' /usr/local/etc/openldap/create.ldif
```

5. Change auth config
```
sed -i -E 's/^(suffix[[:blank:]]*).*/\1"'"$LDAP_DN_BASE"'"/' /usr/local/etc/openldap/slapd.conf \
  && sed -i -E 's/^(rootdn[[:blank:]]*).*/\1"'"$LDAP_ROOT_DN"'"/' /usr/local/etc/openldap/slapd.conf \
  && sed -i -E 's/^(database[[:blank:]]*).*/\1'"$LDAP_DATABASE"'/' /usr/local/etc/openldap/slapd.conf \
  && sed -i -E 's/^(rootpw[[:blank:]]*).*/\1'"$LDAP_ROOT_PW"'/' /usr/local/etc/openldap/slapd.conf
```

6. Restart container
```
docker restart <container>
```

7. Inside to the container and configure the environment variables in 2. again

8. Create new database
```
ldapadd -x -h localhost -D "${LDAP_ROOT_DN}" -w "${LDAP_ROOT_PW}" -f /usr/local/etc/openldap/create.ldif
```

9. Restart container again (6.)

