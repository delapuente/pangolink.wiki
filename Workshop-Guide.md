## Prerequisites
To complete this workshop you will need a laptop, preferably with Linux or OSX, an Android phone and a USB wire to connect the phone with the laptop.

Before attending the workshop, ensure you have registered in the services below and you have all the software properly installed. It's convenient if you try to complete the next section, [Set up the environment](#set-up-the-environment), too.

Install [git](https://git-scm.com/), [`node 6.x`](https://nodejs.org/en/) and [`bower`](https://bower.io/) on your system. If you never used git before, [practice a little on-line](https://try.github.io/levels/1/challenges/1).

Create an account on [gravatar.com](http://gravatar.com/) and upload a new avatar for your e-mail address. It is optional but convenient if you add a secondary e-mail address.

Create an account on [ngrok.com](https://ngrok.com/) and download the [ngrok client](https://ngrok.com/download) and add it to the PATH. [Read the docs](https://ngrok.com/docs/2#getting-started) to see how to use it.

You will use [Chrome Canary](https://www.google.com/chrome/browser/canary.html) (or [Chrome Dev](https://www.chromium.org/getting-involved/dev-channel) if you are on Linux) for developing but you should install [Chrome for Android](https://play.google.com/store/apps/details?id=com.android.chrome&hl=en) in your mobile device too.

Use your favorite editor for hacking!

Finally, [read the README](https://github.com/delapuente/pangolink#pangolink) and this section completely.

## Set up the environment
Start by cloning the repository and setup the initial state:

```sh
$ git clone https://github.com/delapuente/pangolink.git
$ cd pangolink
$ git checkout web-application
```

Now branch the initial state and use it to commit your changes and follow the workshop:

```sh
$ git checkout -b workshop
```

Finally install server and front-end dependencies:

```sh
$ cd server
$ npm install
$ cd ../app
$ bower install
$ cd ..
```

## First run
Go to the root server of the repository and run the server:

```sh
$ node server/index.js
```

> If you can not start the server because your port is in use or you are a power user and want to simply use another port, edit `server/index.js`, line `92` and replace port `8000` for whatever you want. Just notice ports under `1024` require super user permissions.

In case you want stop the server, **press `ctrl+c`** in the terminal.

You can now open your application and visit `localhost:800` but since Pangolink! is a sharing web application, **it is strongly recommended** you open an `https` tunnel in the Internet and use that address:

```sh
$ ngrok http 8000
```

If it works, you will see something similar to this:

![ngrok result](https://cloud.githubusercontent.com/assets/757942/16678727/711fc7f8-44ff-11e6-892c-37e1a408cd11.png)

> Keep ngrok running even if you stop and restart the `node` server. Relaunching `ngrok` will generate a different URL for your web application and the former will be no longer available. If this happened to you, remember to set up Pangolink! again by following the steps in the next section.

Use the `https` address to open the web app in Canary:

![Pangolink running in Canary](https://cloud.githubusercontent.com/assets/757942/16703471/904e7ec6-458b-11e6-9f13-2cea5c9784fb.png)

Grant _displaying notifications_ permissions to the application and enter your main e-mail address to setup the application in desktop.

Use the same URL to visit your web application in Chrome for Android. Grant permissions and use the secondary e-mail address to setup the application in mobile (if you don't have a secondary e-mail address, just invent one. **Don't use the same**. It won't have avatar but that does not matter).

You will see two identifiers in the form of URLs near your avatar, one in the desktop and the other in the phone. In order for the desktop to be able of sending files to the phone, visit the URL provided in the phone from desktop. Add an alias (i.e. __mobile__) and accept.

To allow the mobile device to send files to desktop, visit the URL provided by desktop in the mobile device. Again, add an alias (i.e. __desktop__) and accept.

![Interchange the ids](https://cloud.githubusercontent.com/assets/757942/16703469/8922c27e-458b-11e6-9757-4b751974b968.png)

Now you can send files from desktop to mobile and vice-versa. Try it! Incoming files will appear in the bottom black list. Display it by clicking on the yellow arrow.

![File received](https://cloud.githubusercontent.com/assets/757942/16701859/42a99e36-4580-11e6-813c-5b5a60277e64.png)

> If you don't see the received file, reload the application.

## Debugging the mobile application

To debug Chrome for Android you will use Chrome Canary. Follow [this Google's guide](https://developers.google.com/web/tools/chrome-devtools/debug/remote-debugging/remote-debugging?hl=en) to setup your environment.

## Resetting the application

Sadly, when working with service workers it is extremely easy to get stuck on a bugged service worker. If you want to restart the state of the application, go to the "Application" tab, then click on "Clear Storage" section. Check all the options and press "Clear site data" button.

![Clear storage panel](https://cloud.githubusercontent.com/assets/757942/16701716/2f300bb6-457f-11e6-9690-d566e841d5d8.png)

## Offline first
If you come from the previous section, ignore the next section. But if you want to restore the project to this specific starting point, continue reading:

### Save and reset your working directory

In order to save your latest changes in the `workshop` branch, do:

```sh
$ git add .
$ git commit -am'Saving latest changes'
```

Now checkout the `web-application` starting point:

```sh
$ git checkout web-application
$ git clean -fd
```

Finally, go to a custom branch:

```sh
$ git checkout workshop-offline-first
```

### Hands on

Take a look at the [diff](https://github.com/delapuente/pangolink/compare/web-application...offline) and reproduce the changes in your working directory. Restart the server if you need to and reload both mobile and desktop applications.

Look at the "Service Workers" section to see the registered script and take a look at the "Cache Storage" section to see the Pangolink! assets cached.

![Registered service workers](https://cloud.githubusercontent.com/assets/757942/16702706/75306aba-4585-11e6-8c34-c2385cc5a7de.png)

![Cache Storage](https://cloud.githubusercontent.com/assets/757942/16702702/69478dd2-4585-11e6-959f-02304eb0f9b7.png)

The slides for this lesson are in the [Getting offline](http://delapuente.github.io/presentations/from-web-app-to-pwa/#/5) section.

### Extra

What is the problem of this fetching strategy? Clue: supposing the local cache is always faster, what happens if now you update your gravatar?

Could you implement an strategy network first that go to network and just in case the request fails, use the local cache?

Which other strategies can you imagine?

## Platform integration
If you successfully completed previous section, ignore the next section. But if you could not complete the exercise, follow these steps:

### Save and reset your working directory

In order to save your latest changes in the `workshop` branch, do:

```sh
$ git add .
$ git commit -am'Saving latest changes'
```

Now checkout the `offline` starting point:

```sh
$ git checkout offline
$ git clean -fd
```

Finally, go to a custom branch:

```sh
$ git checkout workshop-platform-integration
```

### Hands on

Take a look at the [diff](https://github.com/delapuente/pangolink/compare/offline...manifest) and reproduce the changes in your working directory. Restart the server if you need to and reload the mobile application. You will see how the UI is colored in yellow.

Now try to add the web application to your home screen by tapping on the browser menu, then tap on "Add to home screen".

The slides for this lesson are in the [Integrating with the mobile platform](http://delapuente.github.io/presentations/from-web-app-to-pwa/#/6) section.

### Extra

Experiment changing the `background_color`, the `theme_color` (and meta tag), `orientation` and `display` properties.

What happen if you would add a new friend to the mobile app?

## Push notifications integration
In order to save your latest changes in the `workshop-platform-integration` branch, do:

```sh
$ git add .
$ git commit -am'Saving latest changes'
```

Now checkout the `manifest` starting point:

```sh
$ git checkout manifest
$ git clean -fd
```

It is **very important** at this point to run `npm` again to install the new push dependencies.

```sh
$ cd server
$ npm install
$ cd ..
```

Finally, go to a different custom branch:

```sh
$ git checkout workshop-adding-push-notifications
```

### Hands on

Take a look at the [diff](https://github.com/delapuente/pangolink/compare/manifest...notifications) and reproduce the changes in your working directory.

Export an environment variable named `PANGOLINK_GCM_API_KEY` with the API key **provided in the workshop** (or [get your own](https://developers.google.com/web/updates/2015/03/push-notifications-on-the-open-web?hl=en#create-a-new-google-developer-project)), restart the server and reload both mobile and desktop applications.

![Endpoints](https://cloud.githubusercontent.com/assets/757942/16703415/dde979c0-458a-11e6-92f6-d8ceefd29453.png)

Check the output of the terminal to see how both devices register with different ids and endpoints. Now lock the phone and use desktop to send a file to the mobile. Wait for the notification to show and tap on the notification.

The slides for this lesson are in the [Getting notifications](http://delapuente.github.io/presentations/from-web-app-to-pwa/#/7) section.

### Extra

Try to close the mobile application. Send it another file from the browser, tap on the notification and see what happens? Is it what you expected?

Instead of simply opening or focusing Pangolink!, try to use [`Client#postMessage()`](https://developer.mozilla.org/en-US/docs/Web/API/Client/postMessage) to communicate with the client and display the list of files.

## Further discussion
[WIP]

## F.A.Q.
[WIP]