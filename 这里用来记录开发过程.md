## 背景
已经基本了解vue的开发过程以及一些实现，就差vue的最后一块拼图：vue-ssr了（当然截止发稿时还有vue-press没用过，更新的好快-。-）

## vue-ssr
这个东西主要解决的问题是
1. 首屏加载
2. seo优化

如果是spa项目的话，所有的内容都是通过异步加载，vue框架来实现路由和渲染的，爬虫无法获得ajax的数据，导致难以进行seo优化

vue-ssr实现的功能是，将前端代码与后端部分逻辑打包，放到服务端通过路由找到需要渲染的组件，内部将数据渲染到打包的模板里，经过代码分割等一系列优化方式将渲染后的html直接吐给客户端。

整个框架的搭建可以参考我fork的仓库，里面已经讲的很详细。
### 踩坑1
当你更新vue-loader到v15的时候，现在需要配合一个 webpack 插件才能正确使用
```javascript
// webpack.config.js
const { VueLoaderPlugin } = require('vue-loader')

module.exports = {
  // ...
  plugins: [
    new VueLoaderPlugin()
  ]
}
```
当你需要从npm导入css时，原项目里使用的白名单是
```javascript
// webpack 配置
externals: nodeExternals({
  whitelist: /\.css$/
})
```
现在你需要改成
```javascript
externals: nodeExternals({
  whitelist: [/\.css$/, /\?vue&type=style/]
})
```

然后就是重头戏了：
### 我以前的项目是spa，我想改成ssr，应该怎么做？
首先，我们基于这个仓库进行迁移
### 代码迁移
* 将你的src文件夹中的所有文件拷贝到根目录中
* 如果你的api是使用axios封装的，也拷贝过来
### 代码修改与追加
* 如果你的webpack配置曾经扩展过alias，这里我们也要在webpack配置文件中copy一份
![](https://github.com/litong534/vue-ssr-template/blob/master/docs/1.png)
* 你的cssloaders，需要使用vue-style-loader，将css装载到页面中，生成行内样式
这里我们查看[npm官网中vue-style-loader的介绍](https://www.npmjs.com/package/vue-style-loader)可以查到，与style-loader不同的是，它是支持ssr的，而在ssr中使用style-loader会报window找不到的错误，这也算是踩的一个坑吧。。。
* 如果你需要使用autoprefixer的话，还需要安装postcss，postcss-loader等，在你的cssloader中添加postcss-loader，然后在根目录添加.postcssrc.js，最后在package.json里增加browserslist项，用于告知环境。
* 你还需要根据你的项目配置babel，如果你需要写render function的话，需要安装配置transform-vue-jsx。
### main.js => app.js
以前的main.js是用于初始化vue实例以及整合vue-router/vuex和其他依赖的，迁移到ssr之后，我们需要把逻辑放到app.js中，app.js现在用于创建vue的实例。

**router**

router几乎不用变，有一个优化的方式是使用import来将代码拆分，这样可以实现代码的按需加载
### 踩坑2
一开始我没有配babel，这里使用import的时候总是报"import应该放到代码顶层"的错，配了babel之后就可以正常使用了。
![](https://github.com/litong534/vue-ssr-template/blob/master/docs/2.png)

**vuex**

vuex的变化，你可以根据你原来的代码结构来，因为我原来没有使用vuex，所以我就直接在vuex.Store中初始化了state、action和mutation。
之前我们使用api来进行数据交互，在ssr中是如何交互的呢？
（留坑，以后再更）
