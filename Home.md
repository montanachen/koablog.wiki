* Start

Windows PowerShell
著作權 (C) Microsoft Corporation. 著作權所有，並保留一切權利。

PS D:\montana> cd koablog
PS D:\montana\koablog> dir


    目錄: D:\montana\koablog


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----      2018/3/26  下午 04:34                lib
d-----      2018/3/26  下午 04:34                views
-a----      2018/3/24  上午 10:21           1193 app.js
-a----      2018/3/24  上午 10:21           1598 test.js


PS D:\montana\koablog> **npm init**
This utility will walk you through creating a package.json file.
It only covers the most common items, and tries to guess sensible defaults.

See `npm help json` for definitive documentation on these fields
and exactly what they do.

Use `npm install <pkg>` afterwards to install a package and
save it as a dependency in the package.json file.

Press ^C at any time to quit.
package name: (koablog)
version: (1.0.0)
description:
entry point: (app.js)
test command:
git repository:
keywords:
author:
license: (ISC)
About to write to D:\montana\koablog\package.json:

{
  "name": "koablog",
  "version": "1.0.0",
  "description": "",
  "main": "app.js",
  "directories": {
    "lib": "lib"
  },
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}


Is this ok? (yes)
PS D:\montana\koablog> npm install koa
npm notice created a lockfile as package-lock.json. You should commit this file.
npm WARN koablog@1.0.0 No description
npm WARN koablog@1.0.0 No repository field.

+ koa@2.5.0
added 38 packages in 10.222s
PS D:\montana\koablog> npm install koa --save
npm WARN koablog@1.0.0 No description
npm WARN koablog@1.0.0 No repository field.

+ koa@2.5.0
updated 1 package in 4.403s
PS D:\montana\koablog> npm i koa-logger koa-router koa-body --save
npm WARN koablog@1.0.0 No description
npm WARN koablog@1.0.0 No repository field.

+ koa-body@2.5.0
+ koa-router@7.4.0
+ koa-logger@3.2.0
added 26 packages in 6.996s
PS D:\montana\koablog>