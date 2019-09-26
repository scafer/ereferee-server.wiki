# Deploying ASP.Net core application to Heroku Cloud

<a href="#">
    <img src="https://res.cloudinary.com/practicaldev/image/fetch/s--K2q0A5SX--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/2elgd5zp07wkeilkna63.png" align="right" width="15%" height="15%"/>
</a>

**By:** Sandro Ferreira - Sept. 27, 2019 

### Requirements:
* [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
* [Visual Studio](https://visualstudio.microsoft.com/)
* [Docker desktop](https://www.docker.com/products/docker-desktop)

## Creating a new release:
To create a new release of your application execute the following command on the project solution directory (where the .sln file is).
> $ dotnet publish -c Release

The new release is now created, navigate to the following path to find it:
> .\bin\release\netcoreapp2.0\publish

## Creating a docker file:
On the publish folder create a new file and name it: **Dockerfile**

Add the following contents to it:
````
FROM mcr.microsoft.com/dotnet/core/aspnet:2.1-stretch-slim AS base
WORKDIR /app
COPY . .
CMD ASPNETCORE_URLS=http://*:$PORT dotnet <solution name>.dll
````

## Publishing the application to Heroku:
Run the following command to login into your Heroku account. You'll be prompted to enter any key to go to your web browser to complete login. The CLI will then log you in automatically.
> $ heroku login

Login in to container registry:
> $ heroku container:login

Push the docker image to Heroku:
> $ heroku container:push web -a heroku-app-name

Release the container on Heroku:
> $ heroku container:release web -a heroku-app-name

You can now access your app:
> $ heroku open -a herolu-app-name

**End.**

