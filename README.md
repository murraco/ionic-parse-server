# Ionic Parse Server

> [!NOTE]
> Archived and read-only. Written for Ionic 3, Cordova and Angular 4; it no longer builds because the dependency versions in `package.json` are mutually incompatible.

A simple starter for integrating Ionic 3, Angular 4+ and Parse Server. It provides a small PoC (Proof of Concept) app for adding/removing scores and uses signin/signout based on Parse Server. You can just use it as the foundation for your next big app.

## Stack

![](https://img.shields.io/badge/ionic_3-✓-blue.svg)
![](https://img.shields.io/badge/angular_4+-✓-blue.svg)
![](https://img.shields.io/badge/parse_server-✓-blue.svg)

## Screenshots

<p align="center">
  <img src="signin.png" width="40%" alt="Sign in screen" />
  <img src="home.png" width="40%" alt="Home screen" />
</p>

## Introduction

### Ionic Framework

The Ionic framework allows for the creation of highly interactive, **cross-platform mobile applications** that can be deployed across iOS, Android, and Windows devices. These hybrid applications include native functionalities, exhaustive gestures, and customizable tools to enhance user-friendliness. Those powerful capabilities are brought to Ionic because it provides mobile-friendly `HTML`, `JS`, and `CSS` components to developers.

Some of its advantages are:

- Open source
- Code once, run on all mobile devices
- One programming language for all mobile OS
- Use of well-known web technologies
- A huge community

### Parse Server

**Parse Server** is an open source version of the Parse backend that can be deployed to any infrastructure that can run `Node.js`. It works with the Express web application framework and can be added to existing web applications, or run by itself. Its repository on [GitHub](https://github.com/parse-community/parse-server) is very active, so even if you didn't use the hosted Parse platform before, its open source version is a wise choice if you need to build a backend for your mobile app or your clients' apps.

Parse offers a backend to store data, push notifications, social media integration for your app etc. The features provided tend to be helpful in prototyping quickly.

- **General Purpose**: Open Source
- **Hosting**: Self-hosting or Parse Server Hosting providers. Supports local testing and development
- **Custom Code**: Supported via Cloud Code
- **Database**: MongoDB
- **Push**: Supports push notifications for Android and iOS. Also users can manage Push Notifications campaigns
- **Storage**: No restricted time limits and no file storage restrictions. Control over backup, restore and database indexes
- **Ideal for**: General purpose applications

## File structure

```text
ionic-parse-server/
│
├── .sourcemaps/
│   └── main.js.map
│
├── resources/                    # Icons and splash screens
│
├── src/
│   ├── app/
│   │   ├── app.component.ts
│   │   ├── app.constant.ts
│   │   ├── app.module.ts
│   │   ├── app.scss
│   │   └── main.ts
│   │
│   ├── assets/
│   │   ├── icon/
│   │   │   └── favicon.ico
│   │   └── images/
│   │       ├── logo.png
│   │       └── placeholder.png
│   │
│   ├── pages/
│   │   ├── about/
│   │   │   ├── about.html
│   │   │   ├── about.ts
│   │   │   └── about.scss
│   │   │
│   │   ├── contact/
│   │   │   ├── contact.html
│   │   │   ├── contact.ts
│   │   │   └── contact.scss
│   │   │
│   │   ├── home/
│   │   │   ├── home.html
│   │   │   ├── home.ts
│   │   │   └── home.scss
│   │   │
│   │   ├── signin/
│   │   │   ├── signin.html
│   │   │   ├── signin.ts
│   │   │   └── signin.scss
│   │   │
│   │   ├── signup/
│   │   │   ├── signup.html
│   │   │   ├── signup.ts
│   │   │   └── signup.scss
│   │   │
│   │   └── tabs/
│   │       ├── tabs.html
│   │       └── tabs.ts
│   │
│   ├── providers/
│   │   ├── auth/
│   │   │   └── auth.ts
│   │   └── parse/
│   │       └── parse.ts
│   │
│   ├── theme/
│   │   └── variables.scss
│   │
│   ├── declarations.d.ts
│   ├── index.html
│   ├── manifest.json
│   └── service-worker.js
│
├── typings/
│   └── cordova-typings.d.ts
│
├── .editorconfig                 # Defines coding styles between editors
├── .gitignore                    # Example git ignore file
├── config.xml                    # Cordova configuration file
├── ionic.config.json             # Ionic configuration file
├── ionic.project                 # Ionic project name
├── LICENSE                       # MIT License
├── package.json                  # Defines our JavaScript dependencies
├── package-lock.json             # Defines our exact JavaScript dependencies tree
├── README.md                     # This file
├── tsconfig.json                 # Defines the root files and the compiler options
├── tslint.json
└── *.png                         # Images for the README.md
```

## Quick start

1. Install Ionic

  ```bash
  $ npm install -g ionic cordova
  ```
  
2. Install and run Parse Server

  ```bash
  $ npm install -g parse-server mongodb-runner
  $ mongodb-runner start
  $ parse-server --appId APPLICATION_ID --masterKey MASTER_KEY --databaseURI mongodb://localhost/test
  ```
  
  > You can use any arbitrary string as your application id and master key. These will be used by your clients to authenticate with the Parse Server. The application id and the Parse URL can be changed in `src/app/app.constant.ts`.

3. Fork this repository and clone it
  
  ```bash
  $ git clone https://github.com/<your-user>/ionic-parse-server
  ```
  
4. Navigate into the folder  

  ```bash
  $ cd ionic-parse-server
  ```
  
5. Install NPM dependencies

  ```bash
  $ npm install
  ```
  
6. Run the project

  ```bash
  $ ionic serve
  ```
  
7. Navigate to `http://localhost:8100` in your browser

## Adding Parse Server to an existing project

1. Go to the project directory:

```bash
cd my-project
```

2. Install Parse SDK by running the following command

```bash
npm install parse --save
```

3. Import `Parse`

```js
import { Parse } from 'parse';
```

4. Declare your `parseAppId` and `parseServerUrl`

```js
private parseAppId: string = 'APPLICATION_ID';
private parseServerUrl: string = 'http://localhost:1337/parse';
```

5. Initialize it on the constructor

```js
constructor() {
  this.parseInitialize();
}

private parseInitialize() {
  Parse.initialize(this.parseAppId);
  Parse.serverURL = this.parseServerUrl;
}
```
**That's all!** Just create a provider, import Parse and start writing code

## License

Released under the [MIT License](LICENSE).
