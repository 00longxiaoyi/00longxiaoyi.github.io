{
  "title": "js 中无法监听到onScroll事件",
  "date": "2022-06-16T14:34:48+08:00",
  "slug": "js中无法监听到onScroll事件",
  "url": "/2022/06/16/js中无法监听到onScroll事件/",
  "tags": [
    "js"
  ],
  "categories": [
    "js"
  ],
  "description": "js 中无法监听到onScroll事件",
  "aliases": [
    "/js/202306161434/"
  ]
}


#### 问题描述
有个项目中，需要监听子组件中是否滑动，最初想到了window全局监听，却发现根本监听不到。后想到`onScroll`Api，这次记录一下在`onScroll`Api中踩过的坑。

#### 样例
```html
<div>
      <div onScroll="onScrollCB()" class="scrollDiv">
        <img src="https://img0.baidu.com/it/u=554275960,1123388892&fm=253&fmt=auto&app=138&f=JPEG?w=800&h=500" />
        <img src="https://img0.baidu.com/it/u=554275960,1123388892&fm=253&fmt=auto&app=138&f=JPEG?w=800&h=500" />
        <img src="https://img0.baidu.com/it/u=554275960,1123388892&fm=253&fmt=auto&app=138&f=JPEG?w=800&h=500" />
        <img src="https://img0.baidu.com/it/u=554275960,1123388892&fm=253&fmt=auto&app=138&f=JPEG?w=800&h=500" />
        <img src="https://img0.baidu.com/it/u=554275960,1123388892&fm=253&fmt=auto&app=138&f=JPEG?w=800&h=500" />
        <img src="https://img0.baidu.com/it/u=554275960,1123388892&fm=253&fmt=auto&app=138&f=JPEG?w=800&h=500" />
      </div>
      你好 你好 你好
    </div>
    <script>
    window.addEventListener("scroll", () => {
      console.log("全局滑动");
    });

    function onScrollCB() {
      console.log("div内滑动");
    }
  </script>
```
如果上面那样写，其实永远无法打印`div内滑动`，因为滑动事件并没有发生在所监听的div中，只有滑动发生在所监听的div中`onScroll`才会被触发。

#### 解决
解决方法其实很简单，给需要监听的div添加一个高度限制，并允许滑动。就能让滑动发生在div内。
```css
.scrollDiv {
  height: 400px;
  overflow: auto;
}
```
> 需要注意的是，div内内容的高度必须高于或宽度宽于div所限制的高度或宽度，才能让div滑动起来。


{{< notice "" >}}

感谢观看，如果对你有帮助可以关注本站，龙小亦在此谢过了😊

{{< /notice >}}
