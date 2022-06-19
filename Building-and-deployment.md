___

### ⚠️This wiki is still under construction. Some information might be incomplete. Please do not use this as reference at the moment.

___

# Table of contents

## Building the app
100ms-web app is just like any react application. To build the app, just run

```bash
yarn build
```

if everything goes well, you should see something like this in the terminal.

```bash
webpack 5.70.0 compiled successfully in 22546 ms
✨  Done in 30.72s.

```

all the files that got built in the above step are in the `build/` directory. This is all we need to deploy. The files are just plain HTML/CSS/JS and could be deployed in many different ways. We discuss most famous ones below.

## Deploying the code
### Netlify
deploying 100ms-web to [Netlify](https://www.netlify.com/) is straightforward and same as deploying any project to Netlify. There are two ways to deploy to Netlify
* [Deploying your repo via git](#deploying-your-repo-via-gitrecommended)
* [Deploying the files directly]()

#### Deploying your repo via Git(Recommended)
If you had forked 100ms-web and have customized it, it is highly likely you are using git. If you did, You can directly deploy to Netlify. Netlify supports github, gitlabs and bitbucket. Netlify has great documentation on how to do it.
* [A Step-by-Step Guide: Deploying on Netlify
](https://www.netlify.com/blog/2016/09/29/a-step-by-step-guide-deploying-on-netlify/)
* [Netlify Tutorial –Deploying from Git(Video)](https://youtu.be/4h8B080Mv4U)

#### Deploying the files Directly
If you want to directly upload your files, Netlify provides a very easy drag & drop interface for it.
* [Netlify Tutorial – Drag and drop deploys on Netlify
(Video)](https://youtu.be/etZ9HSUoTPU)

___

### Note: 

We recommend using git in general if you are planning to use this code for production. Only use Direct method if you want to quickly test something or do some proof-of-concept.
___


If you are interested in Netlify's CI/CD or just want to learn more about deploying to Netlify, please check their docs [here](https://docs.netlify.com/site-deploys/create-deploys/)

### Vercel
 <<TODO:>>


### Webserver(Nginx/Apache etc.)
<<TODO:>>


### Docker
<<TODO:>>
 