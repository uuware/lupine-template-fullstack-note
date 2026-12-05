# lupine-template-fullstack-note

An app with sign-in and notes kept on the server for the web, iOS, Android, macOS and Windows: tabs, a side menu, settings, themes, languages, and its API with a database. Made with [Lupine.js](https://github.com/uuware/lupine.js) · [Live demo](https://uuware.github.io/lupine-template-fullstack-note/)

<!-- screenshots macos=1 windows=17 web=/ ios=1,22 android=4,8 -->
<table>
  <tr><th>macOS</th><th>Windows</th><th>Web</th></tr>
  <tr><td><a href="apps/lupine-template-fullstack-note/docs/macos-1-home.png"><img src="apps/lupine-template-fullstack-note/docs/macos-1-home.png" width="253" alt="macOS"></a></td><td><a href="apps/lupine-template-fullstack-note/docs/windows-17-notes.png"><img src="apps/lupine-template-fullstack-note/docs/windows-17-notes.png" width="253" alt="Windows"></a></td><td><a href="apps/lupine-template-fullstack-note/docs/web-1.png"><img src="apps/lupine-template-fullstack-note/docs/web-1.png" width="253" alt="Web"></a></td></tr>
</table>
<table>
  <tr><th colspan="2">iOS</th><th colspan="2">Android</th></tr>
  <tr><td><a href="apps/lupine-template-fullstack-note/docs/ios-1-home.png"><img src="apps/lupine-template-fullstack-note/docs/ios-1-home.png" width="183" alt="iOS"></a></td><td><a href="apps/lupine-template-fullstack-note/docs/ios-22-home-dark.png"><img src="apps/lupine-template-fullstack-note/docs/ios-22-home-dark.png" width="183" alt="iOS"></a></td><td><a href="apps/lupine-template-fullstack-note/docs/android-4-chinese.png"><img src="apps/lupine-template-fullstack-note/docs/android-4-chinese.png" width="183" alt="Android"></a></td><td><a href="apps/lupine-template-fullstack-note/docs/android-8-components.png"><img src="apps/lupine-template-fullstack-note/docs/android-8-components.png" width="183" alt="Android"></a></td></tr>
</table>
<!-- /screenshots -->

## A new project from it

```bash
npx create-lupine@latest my-notes
# choose fullstack-note
```

## Or this repository

```bash
npm install
cp .env-sample .env                                   # then fill in the keys (CRYPTO_KEY ...)
npm run dev                                           # the site, http://localhost:11080
npm run native -- macos   --app=lupine-template-fullstack-note --run
npm run native -- ios     --app=lupine-template-fullstack-note --run
npm run native -- android --app=lupine-template-fullstack-note --run
npm run native -- windows --app=lupine-template-fullstack-note --run
npm run native -- test macos --app=lupine-template-fullstack-note            # its tests
npm run native -- android --app=lupine-template-fullstack-note --release --env=.env.mobile   # for the stores: WEB.API_BASE_URL of .env.mobile
```

Read `apps/lupine-template-fullstack-note/README.md` for the first start (`CRYPTO_KEY` of `.env`; the tables are made when they are first needed) and where each part is. The apps for phones and desktops need their tools (Xcode, Android Studio, Visual Studio): `npx lupine-native doctor` tells what is missing. See [Getting started](https://uuware.github.io/lupine.js/en/native/started).

## GitHub Pages

`npm run build`, then `npm run cp-docs` copies the page to `docs/`; in the settings of the repository, Pages from the `docs` folder of the branch. In a repository of another name, rename the folder `apps/lupine-template-fullstack-note/web/src/lupine-template-fullstack-note` and the paths in its `index.tsx`, `index.html`, `404.html` and in `lupine.json`.

---

Powered by [Lupine.js](https://github.com/uuware/lupine.js). If you find it helpful, a star on [GitHub](https://github.com/uuware/lupine.js) is always appreciated ⭐️
