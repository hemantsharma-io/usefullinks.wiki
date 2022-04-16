### OpenLdap
#### OpenLDAP container
https://hub.docker.com/r/bitnami/openldap/

#### OpenLDAP docker compose file
```yml
version: '2'

networks:
  my-network:
    driver: bridge
services:
  openldap:
    image: bitnami/openldap:2
    ports:
      - '1389:1389'
      - '1636:1636'
    environment:
      - LDAP_ADMIN_USERNAME=admin
      - LDAP_ADMIN_PASSWORD=adminpassword
      - LDAP_USERS=user01,user02
      - LDAP_PASSWORDS=password1,password2
    networks:
      - my-network
    volumes:
      - 'openldap_data:/bitnami/openldap'
volumes:
  openldap_data:
    driver: local
```

#### how to find admin password in OpenLdap bitnami container CLI
```console
cd /bitnami/openldap/slapd.d/cn=config
cat 'olcDatabase={2}hdb.ldif'
```

#### Dockerfile to create a asp.net core application's docker image from published folder contents
```yml
FROM mcr.microsoft.com/dotnet/sdk:6.0 as runtime
WORKDIR /abc
COPY published/. ./
ENTRYPOINT ["dotnet", "CookieAuthenticationSample.dll"]
```

#### How input port number from docker cmd/cli for a asp.net core image
```docker
docker run -it --rm -p 5000:5000 -p 5001:443 -e ASPNETCORE_HTTPS_PORT=https://+:5001
           -e ASPNETCORE_URLS=http://+:5000 --name aspnetcore_sample aspnetapp
```