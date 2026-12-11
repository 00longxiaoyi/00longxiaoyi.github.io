{
  "title": "css:text-align 两端对齐常见问题",
  "date": "2022-10-16T13:55:54+08:00",
  "slug": "css:text-align 两端对齐常见问题",
  "url": "/2022/10/16/css\\:text-align 两端对齐常见问题/",
  "tags": [
    "css"
  ],
  "categories": [
    "css"
  ],
  "description": "css:text-align: justify;兼容性问题",
  "aliases": [
    "/css/202310161355/"
  ]
}

#### 兼容性问题
text-align: justify;两端对齐IE、火狐不兼容解决方案
text-align: justify;在火狐与IE中不起作用。加上下边两行就阔以啦！
```css
text-align: justify;
word-break: break-all;
text-justify: distribute;
```

#### 单行无法两端对齐
text-align: justify;最后一行是无法生效的，如果只有一行，就会默认为是最后一行。
我们可以通过设置`justify-all`或者`text-align-last`就阔以解决这个问题
```css
justify-all: justify;
/* 或者 */
text-align-last: justify;
```
> 需要注意的是`text-align-last`并不是所有浏览器都支持的！

如果遇到了不支持`text-align-last`的浏览器，可以通过`::after`伪元素模拟一行
```css
::after {
  content: "";
  display: inline-block;
  width: 100%;
}
```
> 需要注意的是这样会增加元素的高度。



{{< notice "" >}}

感谢观看，如果对你有帮助可以关注本站，龙小亦在此谢过了😊

{{< /notice >}}
