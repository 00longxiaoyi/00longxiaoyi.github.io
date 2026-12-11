{
  "title": "使用Autoprefixer实现CSS浏览器前缀自动化",
  "date": "2024-11-04T07:10:42.000Z",
  "url": "/css/202411041510/",
  "categories": [
    "css"
  ],
  "tags": []
}

每次写css都需要手动加前缀，烦的不得了。而Autoprefixer作为PostCSS生态核心插件，能自动为CSS属性添加浏览器厂商前缀（如`-webkit-`、`-moz-`）。正好能解决这个问题

### [](#1-安装依赖 "1. 安装依赖")1\. 安装依赖

通过npm安装核心组件：

```bash
npm install postcss-loader autoprefixer postcss --save-dev
```

### [](#2-在webpack中添加配置 "2.在webpack中添加配置")2.在webpack中添加配置

```js
// webpack.config.js
module.exports = {
  module: {
    rules: [
      {
        test: /\.css$/,
        use: [
          'style-loader',
          'css-loader',
          {
            loader: 'postcss-loader',
            options: {
              postcssOptions: {
                plugins: [require('autoprefixer')]
              }
            }
          }
        ]
      }
    ]
  }
};
```

### [](#3-定义目标浏览器 "3.定义目标浏览器")3.定义目标浏览器

在package.json中配置：

```json
"browserslist": [
  "> 1%",
  "last 2 Chrome versions",
  "not IE 11"
]

```

### [](#最终结果 "最终结果")最终结果

```css
.box {
  transform: scale(0.5);
  user-select: none;
}
```

会自动编译成

```css
.box {
  -webkit-transform: scale(0.5);
  transform: scale(0.5);
  -webkit-user-select: none;
  -moz-user-select: none;
  user-select: none;
}
```

感谢观看，如果对你有帮助可以关注本站，龙小亦在此谢过了😊

---

本文采用 [署名-非商业性使用-相同方式共享 4.0 国际](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可协议，转载请注明出处。
