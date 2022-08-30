## NOTE: ⚠️  This page is under construction and the information here might be incomplete. Please reach out to us if you have any queries.

# Web Server
Deploying to webserver is as simple as serving the static files we built. Although, Since 100ms-web uses [React-router](https://reactrouter.com/en/main) for routing, we need to tell our webserver to forward the route requests to the app. The following example uses [Nginx](https://nginx.org/en/) to demonstrate this but the mechanism is similar for other webservers too. Please refer to specific server docs for further info.

## Table of Contents
* [Installing Nginx]()
* [Getting the code onto your server]()

## Installing Nginx
A comprehensive guide on installing Nginx is beyond the scope of this wiki. Nginx has great documentation on how to do it for your favourite Operating System. Checkout their [installation guide](https://nginx.org/en/docs/install.html).

## Getting the code onto your server
There are two ways to go about this. You can
* Either build the webapp on your local system and copy the files to your server via [SFTP](https://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol) using tools like [Cyberduck](https://cyberduck.io/) or [WinSCP](https://winscp.net/eng/index.php).
* or checkout the code from github(or your favourite git hosting) and build it on the server.

We recommend the 2nd approach as it is much cleaner and is also scalable in case if you prefer to automate the whole process.

### checking out the code from github
For the sake of this wiki, we are just using the default 100ms-web repo hosted in github. If you had a customized version of our app in your own repo, please use that.

```bash 
git clone https://github.com/100mslive/100ms-web.git 
```

you should see something like this
```bash
Cloning into '100ms-web'...
remote: Enumerating objects: 11149, done.
remote: Counting objects: 100% (11149/11149), done.
remote: Compressing objects: 100% (2994/2994), done.
remote: Total 11149 (delta 8119), reused 11078 (delta 8075), pack-reused 0
Receiving objects: 100% (11149/11149), 20.17 MiB | 14.05 MiB/s, done.
Resolving deltas: 100% (8119/8119), done.
```

once done, move into that folder

```bash
cd 100ms-web/
```

install the dependencies with
```bash
yarn install
```
or 

```bash
npm install
```

once done, you would see something similar to this

```bash
Done in 64.31s.
ragzzy@9166:~/100ms/100ms-web$
```

then, build the project using
```bash
yarn build
```
or 
```bash
npm run build
```

once the above command executes successfully, you should see a new `build` directory created. This directory contains all the files we need to deploy our app.