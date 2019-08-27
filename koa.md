## 安装
```shell
#生成package.json文件
npm init -y
#安装koa
npm install --save koa
```

## 创建服务
``` node.js
// ctx koa自带的上下文参数
const koa = require('koa')
const app = new koa()
 
app.use( async ( ctx ) => {
  ctx.body = 'hello koa2'
})
 
app.listen(3000)
console.log('[demo] start-quick is starting at port 3000')
```

## 获取get和post参数
```node.js
// get 可以直接在ctx获取query和querystring

// post请求的处理，Koa2没有封装方便的获取参数的方法，需要通过解析上下文context中的原生node.js请求对象req来获取 
// 第一步  安装中间件
npm install --save koa-bodyparser@3

// 引入和使用
const bodyParser = require('koa-bodyparser');
app.use(bodyParser());

// 获取和解析参数
ctx.request.body
```

## 路由中间件
```node.js
//安装
npm install --save koa-router

// 引入和使用
const Koa = require('koa');
const Router = require('koa-router');
 
const app = new Koa();
const router = new Router();
 
router.get('/', function (ctx, next) {
    ctx.body="Hello JSPang";
});
 
app
  .use(router.routes())
  .use(router.allowedMethods());
  app.listen(3000,()=>{
      console.log('starting at port 3000');
  });
// allowedMethods处理的业务是当所有路由中间件执行完成之后,若ctx.status为空或者404的时候,丰富response对象的header头
```

## 静态资源中间件
```node.js
// 安装
npm install --save koa-static
// 引入和使用
const static = require('koa-static')

const staticPath = './static'

app.use(static(
  path.join( __dirname,  staticPath)
))
```
