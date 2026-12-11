{
  "title": "scss 实现日/夜间模式切换",
  "date": "2022-11-03T12:03:08+08:00",
  "slug": "scss-实现日-夜间模式切换",
  "url": "/2022/11/03/scss-实现日-夜间模式切换/",
  "tags": [
    "css",
    "scss"
  ],
  "categories": [
    "css"
  ],
  "description": "scss 实现日/夜间模式切换",
  "aliases": [
    "/css/202311031203/"
  ]
}

有项目需要夜间模式，就开始寻找夜间模式的解决方案。因为项目本身用的是`scss`，所以思路是`scss`切换主题。

#### scss依赖安装(已安装的可以略过)
- 如果是用`vite`构建项目的，直接复制下面这段就好了。

````shell
npm install sass -D
````

或者

````shell
yarn add sass -D
````

- 如果是使用`webpack`构建项目的，安装下面的步骤。
  1. 安装依赖
  ```
  npm install node-sass sass-loader --save-dev 
  或
  yarn add node-sass sass-loader -D
  ```
  2. 在`webpack`配置文件中添加`scss`规则(在`rules`配置下)。
  
````js
    {
      test: /\.scss$/,
      loaders: ['style', 'css', 'sass']
    }
  
````


#### 全局注册scss变量(有需要可以配置)
- 用`vite`构建项目的

````js
export default defineConfig({
  plugins:[vue()],
  // --- 这部分是需要添加的 ---
  //配置sass
  css: {
    preprocessorOptions: {
      // globalVar.scss 和 globalMixin.scss 为你需要全局注入的scss
      scss: {
        additionalData: '@import "../assets/scss/globalVar.scss";@import "../assets/scss/globalMixin.scss";'
      }
    }
  },
  // --- 添加完毕 ---
})
````

- 使用`webpack`构建项目的。
  1. 安装sass-resources-loader
  ```shell
  npm install sass-resources-loader --save-dev
  或
  yarn add sass-resources-loader -D
  ```
  2. 修改`build/utils.js`中的` exports.cssLoaders`函数。
  
````js
  // 定位文件
  function resolveResource(name) {
      return path.resolve(__dirname, '../assets/scss/' + name);
  }

  function generateSassResourceLoader() {
      var loaders = [
        cssLoader,
        'sass-loader',
        {
          loader: 'sass-resources-loader',
          options: {
            // 多个文件时用数组的形式传入，单个文件时可以直接使用 path.resolve(__dirname, '../src/
            // globalVar.scss 和 globalMixin.scss 为你需要全局注入的scss
            resources: [
              resolveResource('globalVar.scss'),
              resolveResource('globalMixin.scss'),
            ]
          }
        }
      ];
      if (options.extract) {
        return ExtractTextPlugin.extract({
          use: loaders,
          fallback: 'vue-style-loader'
        })
      } else {
        return ['vue-style-loader'].concat(loaders)
      }
  }
  
````

  3. 修改之前的return
  
````js
    return {
      css: generateLoaders(),
      postcss: generateLoaders(),
      less: generateLoaders('less'),
      // sass: generateLoaders('sass', { indentedSyntax: true }),
      // scss: generateLoaders('sass'),
      sass: generateSassResourceLoader(),
      scss: generateSassResourceLoader(),
      stylus: generateLoaders('stylus'),
      styl: generateLoaders('stylus')
    }
  
````


#### 新建`themes.scss`(主题配置)文件，实现不同主题配色方案

````scss
  $themes: (
    // 明亮主题
    light: (
      bg_color: #ffffff,
      font_color: #1c1c1e,
      border_color: rgba(0, 0, 0, 0.1)
    ),
    // 黑暗主题
    dark: (
      bg_color: hsla(0,0%,13%,1),
      font_color: #ffffff,
      border_color: rgba(255, 255, 255, 0.4)
    )
  );

  // 这个是为了后面演示
  $--n-border-r: 4px;
````


#### 新建`handleTheme.scss`文件，控制主题配色。

````scss
  // 引入刚才建立的主题配色样式文件
  @import "./themes.scss";
  //遍历主题map
  @mixin themeify {
    @each $theme-name, $theme-map in $themes {
      //!global 把局部变量强升为全局变量
      $theme-map: $theme-map !global;
      //判断html的data-theme的属性值  #{}是sass的插值表达式
      //& sass嵌套里的父容器标识   @content是混合器插槽，像vue的slot
      [data-theme="#{$theme-name}"] & {
        @content;
      }
    }
  }

  // 声明一个根据Key获取颜色的function
  @function themed($key) {
    @return map-get($theme-map, $key);
  }

  // 获取背景颜色
  @mixin background_color($color) {
    @include themeify {
      background-color: themed($color)!important;
    }
  }

  // 获取字体颜色
  @mixin font_color($color) {
    @include themeify {
      color: themed($color)!important;
    }
  }

  // 获取边框颜色
  @mixin border_color($color) {
    @include themeify {
      border-color: themed($color)!important;
    }
  }
````


#### 切换主题
在`app.vue`或者需要用到主题切换的组件中。

````jsx
// 在js部分
import { onMounted, ref } from "vue";

// 可以将主题配置写在浏览器storage中。
const theme = ref(window.localStorage.getItem("theme") || "light");

// 加载主题
onMounted(() => {
  window.document.documentElement.setAttribute("data-theme", theme.value);
});

// 切换主题
const changeTheme = () => {
  if (theme.value === "light") {
    theme.value = "dark";
  } else {
    theme.value = "light";
  }
  window.localStorage.setItem("theme", theme.value);
  window.document.documentElement.setAttribute("data-theme", theme.value);
};
````


#### 如何使用样式

````jsx
  // 如果没有将 handleTheme.scss 注册到全局的话需要先引入
  @import "@/styles/handleTheme.scss";

  .details-area, .comment-area {
      background-color: #FFFFFF;
      // 使用mixin
      @include background_color("bg_color");
      // 使用变量
      border-radius: $--n-border-r;
  }

  .community-topic-title {
      font-weight: 700;
      font-size: 22px;
      color: #000;
      @include font_color("font_color");
      padding-top: 0.195rem;
  }
````

`scss` 非常强大，语法也比较多，感兴趣的可以访问官网。

[https://www.sass.hk/](https://www.sass.hk/)


> 需要注意的是：
>   1. 一般建议主题配置样式和其他全局样式分开写，本文中在主题配置样式文件中加入全局样式本身就是不正确的。
>   2. 主题样式和全局样式一般建议全局注册，除非是对项目构建后的大小有要求。


{{< notice "" >}}

感谢观看，如果对你有帮助可以关注本站，龙小亦在此谢过了😊

{{< /notice >}}
