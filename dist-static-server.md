# dist static server

***
***

# browser-sync  

https://github.com/xgqfrms-GitHub/browser-sync  
https://github.com/xgqfrms-GitHub/browser-sync/blob/master/README.md  



```sh
$ npm install -g browser-sync

$ npm i -S browser-sync
``` 

## run

```sh
$ browser-sync start --server --files "./*.*"

## path error ???

$ browser-sync start --server --files "./*.html"



## html folder path (./ === html5)

> app
....dist
....src

## /app/ path
$ browser-sync start --server --files "./dist/*.html & ./dist/*.js"

> http://localhost:3000/dist/index.html (修改 "/"="/dist/">)

```codes
<script type="text/javascript" src="/dist/inline.bundle.js"></script>
<script type="text/javascript" src="/dist/styles.bundle.js"></script>
<script type="text/javascript" src="/dist/main.bundle.js"></script>
``` 


# or 


## /app/dist/ path

```sh
$ cd dist

$ browser-sync start --server --files "./*.html"
``` 

