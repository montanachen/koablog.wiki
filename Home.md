* 箭頭函數 2018.03.28 摘錄 ECMAScript 6 入門 page 77

var f = () => 5;

// 等同於

var f = function (){ return 5 };



var sum = ( num1 , num2 ) => num1 + num2 ;

// 等同於

var sum = function ( num1 , num2 ){

  return num1 + num2

};

實作的例子 koablog\app.js

```js
main().catch(function(error) {
  console.log('error=', error)
})

/*
main().catch(
  (error)=>console.log('error=', error)
)
*/

```





* Start   2018.03.26


PS D:\montana> cd koablog

PS D:\montana\koablog> dir



PS D:\montana\koablog> npm init

PS D:\montana\koablog> npm install koa  --save

PS D:\montana\koablog> npm i koa-logger koa-router koa-body --save

PS D:\montana\koablog>