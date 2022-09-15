### NOTE: ⚠️  Page under construction. Information provided here may be incomplete. Please contact us on discord for more information.
# Vercel
 Deploying to Vercel is pretty much straightforward similar to Netlify. You can start with a [New Vercel app](https://vercel.com/new).
In that page, import your repository from git, Click next

![vercel_wiki_0](https://wiki-assets.100ms.live/wiki_vercel_0.png)

in the next page, Create a team first

![vercel_wiki_1](https://wiki-assets.100ms.live/wiki_vercel_1.png)

then in **Configure Project** section, select **Framework preset** as **Create React App** and then add any extra build settings you want to add. Make sure to add the environment variables for the app below that. For more details See [Environment Variables](https://github.com/100mslive/100ms-web/wiki/Environment-Variables)

![vercel_wiki_2](https://wiki-assets.100ms.live/wiki_vercel_2.png)

---
#### Note:

You can change the environment variables any time later in the settings page of your project dashboard. Every time you change a variable, add/remove a variable, you have to rebuild and make a new deployment for the environment variables to take effect. This is a mandatory step and must be done.

---

Now click deploy. Wait for the project to be deployed. Once it's successful, you should see a screen like this



Click **Go to dashboard**


![vercel_wiki_3](https://wiki-assets.100ms.live/wiki_vercel_3.png)


in the dashboard page, you should be able to see the app by clicking "Visit" button on the deployment screen. Click it to see your app in action. 

That's it. You are all done.
