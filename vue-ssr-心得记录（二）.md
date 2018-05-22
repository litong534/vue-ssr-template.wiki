## 如何渲染的？
vue ssr指明了使用vuex进行异步数据获取，我们来看一眼整个流程
首先，每个组件中获取数据的方式一开始是通过api，现在我们需要重新声明一个属性asyncData，它接受一个对象作为参数，对象中包含了当前的store实例，以及当前的路由实例route，这里我们要使用store派发一个action，并将其返回，如下图

![](https://github.com/litong534/vue-ssr-template/blob/master/docs/4.png)

那么这样写的原因是什么呢？

我们来看看服务端打包的部分

![](https://github.com/litong534/vue-ssr-template/blob/master/docs/3.png)

当路由准备好之后，会通过路由去匹配所有的组件，遍历组件中所有的asyncData方法（如果存在），然后传入当前的store和route，在Promise.all中所有的异步方法会立即执行对应的action方法

![](https://github.com/litong534/vue-ssr-template/blob/master/docs/6.png)

而我们的api全部使用了axios，会返回一个promise对象，这里我们通过异步获得了对应组件所需的数据，通过提交mutation将所有的数据填入state，然后我们将状态附加到上下文，并注入到html中，整个数据初始化就完成了，接下来服务端只要等待对应请求将对应的html渲染完成吐回客户端，就完成了。

## 部署
我们打包entry-client和entry-server，将dist文件夹和index.template.html，server.js一同丢到服务器容器中，使用pm2启动server.js，然后浏览器访问监听的端口，就可以看到效果了。

## 踩坑3

运行之后打开f12，发现。。。我去为啥所有分割的代码全请求了个遍。。。仔细分析了一下生成的html，发现这些chunk都是通过link标签的preload和prefetch属性引入然后加载的（为啥这么加载，为啥这样就加载了还没研究，留个坑。。），去查了一下api，发现有这样一段话

![](https://github.com/litong534/vue-ssr-template/blob/master/docs/8.png)

所以我直接令 type === 'script' 的时候直接返回false，禁止了所有的异步chunk加载，再次部署发现请求加载正常了。不过不知道是不是最佳实践的解决方案。。。

预览请看[这里](http://47.95.250.143:8090)
