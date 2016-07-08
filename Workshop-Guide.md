## Prerequisites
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

You can now open your application and visit `localhost:800` but since Pangolink! is a sharing web application, **it is strongly recommended** you open an `https` tunnel in the Internet and use that address:

```sh
$ ngrok http 8000
```

If it works, you will see something similar to this:

![ngrok result](https://cloud.githubusercontent.com/assets/757942/16678727/711fc7f8-44ff-11e6-892c-37e1a408cd11.png)

> Keep ngrok running even if you stop and restart the `node` server. Relaunching `ngrok` will generate a different URL for your web application and the former will be no longer available. If this happened to you, remember to set up Pangolink! again by following the steps in the next section.

Use the `https` address to open the web app in Canary:

![Pangolink running in Canary](https://cloud.githubusercontent.com/assets/757942/16678732/76c44774-44ff-11e6-8b9d-6761d8ef5ed8.png)

Grant _displaying notifications_ permissions to the application and enter your main e-mail address to setup the application in desktop.

Use the same URL to visit your web application in Chrome for Android. Grant permissions and use the secondary e-mail address to setup the application in mobile (if you don't have a secondary e-mail address, just invent one. **Don't use the same**. It won't have avatar but that does not matter).

You will see two identifiers in the form of URLs near your avatar, one in the desktop and the other in the phone. In order for the desktop to be able of sending files to the phone, visit the URL provided in the phone from desktop. Add an alias (i.e. __mobile__) and accept.

To allow the mobile device to send files to desktop, visit the URL provided by desktop in the mobile device. Again, add an alias (i.e. __desktop__) and accept.

![Interchange the ids](https://cloud.githubusercontent.com/assets/757942/16680166/694c739a-450a-11e6-89ad-e38cdc71c380.png)

Now you can send files from desktop to mobile and vice-versa. Try it! Incoming files will appear in the bottom black list. Display it by clicking on the yellow arrow.

![File received](https://cloud.githubusercontent.com/assets/757942/16680216/a8771a2a-450a-11e6-90dd-acfe75829d2b.png)

> If you don't see the received file, reload the application.

## Offline first
[WIP]

## Platform integration
[WIP]

## Push notifications integration
[WIP]

## Further discussion
[WIP]

## F.A.Q.
[WIP]