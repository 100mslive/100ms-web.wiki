
## NOTE: ⚠️  This page is under construction and the information here might be incomplete. Please reach out to us if you have any queries.

# Table of Contents
 * [Build the app](https://github.com/100mslive/100ms-web/wiki/Building-and-deployment#building-the-app)
 * [Deploying the code](https://github.com/100mslive/100ms-web/wiki/Building-and-deployment#deploying-the-code)
   - [Netlify](https://github.com/100mslive/100ms-web/wiki/Building-and-deployment#deploying-the-code)
   - [AWS](https://github.com/100mslive/100ms-web/wiki/Building-and-deployment#aws)
   - [Vercel](https://github.com/100mslive/100ms-web/wiki/Building-and-deployment#aws)
   - [Web server](#)
   - [Docker](#)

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

all the files that got built in the above step are in the `build/` directory. This is all we need to deploy. The files are just plain HTML/CSS/JS and could be deployed in many different ways. We discuss some popular ones below.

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

#### Note: 

We recommend using git in general if you are planning to use this code for production. Only use Direct method if you want to quickly test something or do some proof-of-concept.
___


If you are interested in Netlify's CI/CD or just want to learn more about deploying to Netlify, please check their docs [here](https://docs.netlify.com/site-deploys/create-deploys/)

### AWS
 There are a couple of ways to deploy CRA apps to AWS. 
* You could use [AWS Amplify](https://aws.amazon.com/amplify/)
* You could just put the static files in an S3 bucket with Cloudfront. 

We recommend the second approach. It's more straightforward and easy to do.

You can follow the below detailed tutorial on how to setup S3 bucket and setup cloudfront. This is a general tutorial but the steps are basically same for 100ms-web too. Just build the project with npm build and use the resulting static files for deployment as shown in the video.

[Deploy React application to Amazon Web Services with HTTPS: S3, Cloudfront, Certificate Manager](https://youtu.be/eKEiKbPaFJg)

Credit: [Sanjeev Thiyagarajan](https://www.youtube.com/c/SanjeevThiyagarajan)

### Vercel
 Deploying to Vercel is pretty much straightforward similar to Netlify. You can start with a [New Vercel app](https://vercel.com/new).
In that page, import your repository from git, Click next
<IMAGE 1 GOES HERE>

in the next page, select Framework preset as Create React App and then add any extra build settings you want to add. Make sure to add the environment variables for the app below that. For more details See [Environment Variables](https://github.com/100mslive/100ms-web/wiki/Environment-Variables)

<IMAGE 2 GOES HERE>

---
#### Note:

You can change the environment variables any time later in the settings page of your project dashboard. Every time you change a variable, add/remove a variable, you have to rebuild and make a new deployment for the environment variables to take effect. This is a mandatory step and must be done.

---

Now click deploy. Wait for the project to be deployed. Once it's successful, you should see a screen like this
<Image 3 goes here>

Click "Go to dashboard"

in the dashboard page, you should be able to see the app by clicking "Visit" button on the deployment screen
<IMAGE 4 Goes Here>

### Webserver(Nginx/Apache etc.)
<<TODO:>>


### Docker
<<TODO:>>
 