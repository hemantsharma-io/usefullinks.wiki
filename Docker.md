#### OpenLDAP container
https://hub.docker.com/r/bitnami/openldap/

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