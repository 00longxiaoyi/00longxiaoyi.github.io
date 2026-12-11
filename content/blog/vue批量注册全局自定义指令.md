{
  "title": "vue批量注册全局自定义指令",
  "date": "2023-03-11T01:42:56+08:00",
  "slug": "vue批量注册全局自定义指令",
  "url": "/2023/03/11/vue批量注册全局自定义指令/",
  "tags": [
    "vue",
    "笔记",
    "踩坑"
  ],
  "categories": [
    "vue"
  ],
  "description": "",
  "aliases": [
    "/vue/202403110142/"
  ]
}

vue3批量注册自定义指令，又双叒叕踩坑了
<!-- more -->

{{< notice "" >}}

之前在vue2中使用过批量注册指令的方法，不过vue2的模式在Vue3中竟然行不通了，我一脸懵逼的琢磨了大半个小时😊，最后还是用了一个不是很完美的方法

{{< /notice >}}


### vue2中批量注册指令
1. 在 `@/utls/directives/init.js` 中收集所有指令创建并进行注册
```js
// @/utls/directives/init.js
import directive1 from '@/utls/directives/directive1'
import directive2 from '@/utls/directives/directive2'
// 构建
const directives = {
  directive1,
  directive2,
}

export default {
  install (Vue) {
    Object.keys(directives).forEach((key) => {
      Vue.directive(key, directives[key])
    })
  },
}
```
2. 在 `mian.js` 中注入指令，就可以在Vue模板中使用指令了
```js
// main.js
import Vue from 'vue'
import directives from './directives/index'
Vue.use(directives)
```

{{< notice "" >}}

如果还有疑问可以去看这位老兄的博客😊

{{< /notice >}}


[vue directive 批量注册自定义指令](https://blog.csdn.net/HH18700418030/article/details/128955606)


### vue3中批量注册指令
> !!!这种写法不一定规范，但是能够解决指令无法注册的问题，步骤一样，方法有点出入
1. `@/utls/directives/` 中插件的写法
```js
// @/utls/directives/directive1
export default (Vue) => {
  Vue.directive("directive1", {
    created(el) {
      // 逻辑代码
    },
    ...
  })
}
```
2. 在 `@/utls/directives/init.js` 中收集所有指令创建并进行注册
```js
// @/utls/directives/init.js
import directive1 from '@/utls/directives/directive1'
import directive2 from '@/utls/directives/directive2'
// 构建指令队列
const directives = [
  directive1,
  directive2,
]
// 注册队列中所有的指令
const initDeretives = (app) => {
  directives.forEach(e => e(app))
}

export default initDeretives;
```
3. `main.js` 中注入插件
```js
// main.js
import { createApp } from 'vue'
import initDeretives from '@/utils/derectives/index.js'

const app = createApp(App)
app.use(initDeretives)
app.mount('#app')
```

{{< notice "" >}}

感谢观看，如果对你有帮助可以关注本站，龙小亦在此谢过了😊

{{< /notice >}}
