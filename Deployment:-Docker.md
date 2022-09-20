# Docker

# Table of Contents
- Building for development
- Building for production

There are two docker setups that come out of the box with the app. one for development and another for production. The development is handled by `Dockerfile.dev` and production is handled by `docker-compose.yml` and `Dockerfile`. This wiki assumes you have docker already installed.

### Building for development

move to the root folder of the project where the `Dockerfile.dev` and `package.json` are located. Then just run

```bash
docker build -f Dockerfile.dev -t 100ms-web .
```
the -f flag tells us to use the `Dockerfile.dev` instead of the default `Dockerfile`. This is mandatory and not using `-f` will make docker build using the production docker file.

the -t flag tags our image. Think of this simply as a human-readable name for the final image. Since we named the image '100ms-web', we can refer to that image when we run a container.

the `.` after the name tells docker that the `Dockerfile.dev` is located in the current directory.


once the build is done, just start the container with 

```bash
docker run -dp 8080:8080 100ms-web
```

Note we use `8080:8080` here because we used the port 8080 and exposed the internal port of the container 8080, feel free to use any port that suits you. Also note that we used `100ms-web` after the port number which should be exactly the same name you used to tag the container with `-t` in the previous section


That's it. Your app is ready. You can visit the app at [http://locahost:8080](http://locahost:8080)


## Building for production