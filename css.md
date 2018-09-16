**各种布局方式的特点？**
* float 需要清楚浮动
* absolute 脱离文档流
* flex ie8不支持，移动端使用较多
* table-ceil 兼容性较好，对 SEO 不友好， 每一个部分为单元格，当其中一个表格高度变化时，另一个自适应
* grid 

**css盒模型**

margin  border  padding  content
IE 不包括 margin， W3C 不包括 padding， border， margin

**css3盒子模型**

* box-sizing: content-box， 采用标准模式解析计算
* box-sizing: border-box, 采用怪异模式解析计算

**JS获取盒子模型的高宽**

**BFC**

Block formatting context 块级格式化上下文

**CSS 模糊底图 + 透明**
```
position: sticky;
opacity: 0.8465;
filter: saturate(124.56%) blur(3.07px);
```




