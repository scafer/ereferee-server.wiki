# Setting Up Development Environment

**By:** Sandro Ferreira - Feb. 02, 2020

* [Visual Studio](https://visualstudio.microsoft.com/)
* [Docker desktop](https://www.docker.com/products/docker-desktop)
* Database Client (Recommended: [DataGrip](https://www.jetbrains.com/datagrip/))

## Visual Studio Setup

Install **ASP.NET and web development** workload.

## PostgreSQL on Docker

### Create Data Volume Container:

``` docker
docker create -v /var/lib/postgresql/data --name postgres-data busybox
```

### Create Postgresql container:

``` Dockerfile
docker run --name postgres -p 5432:5432 -e POSTGRES_PASSWORD=password -d --volumes-from postgres-data postgres
```

### Database Schema:

Create the database schema using the [Database.sql](https://github.com/scafer/escout-server/blob/master/resources/Database.sql) file available on the resources folder.

## Database Connection String

### Defining the connection string:

In order to match the Heroku connection string, it must be created like this:

```xml
<!--Template:-->
postgres://<user>:<password>@<host>:<port>/<database>

<!--Example:-->
postgres://postgres:password@localhost:5432/postgres
```

### Setting the Environment Variables on the Solution:

The environment variables are setted on the launchSettings.json property file. Example:

``` json
{
  "$schema": "http://json.schemastore.org/launchsettings.json",
  "profiles": {
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development",
        "DATABASE_URL": "postgres://postgres:password@localhost:5432/postgres"
      }
    },
    "Docker": {
        "commandName": "Docker",
        "launchBrowser": true,
        "launchUrl": "{Scheme}://{ServiceHost}:{ServicePort}",
        "publishAllPorts": true,
        "useSSL": false,
        "environmentVariables": {
            "ASPNETCORE_ENVIRONMENT": "Development",
            "DATABASE_URL": "postgres://postgres:password@<psql_container_ip>:5432/postgres"
        }
    }
}
```
