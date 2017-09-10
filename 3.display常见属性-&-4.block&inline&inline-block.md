**3.display常见属性：**

> none：元素将不会显示； 
>
> inline：默认，元素显示为内联元素，元素前后没有换行符；
>
> block：元素显示为块级元	素，元素前后带有换行符； 
>
> inline-block：行内块元素。
>
> table：元素将作为块级表格元素来显示（类似于table标签），表格前后有换行符。

**4.block&inline&inline-block：**

> block元素特点：总是在新行上开始，高度、行高、以及底边距都可以自主控制，宽度是其容器的100%,如：div，p，h1，li，ol，ul，form等；
> 
>inline元素特点：和其他元素都在一行；高、行高及顶和底边距都不可改变；宽度就是其文字或图片的宽度，不可改变。如：span、a、label、input、img、strong、em等。

**需要切换inline和block的情况：**
    

 - 让一个inline元素从新行开始； 　
 - 让块元素和其他元素保持在一行上； 　　
 - 控制inline元素的宽高；
 - 无须设定宽度即可为一个块元素设定与文字同宽的背景色。
> inline-block特点：将对象呈递为内联对象，但是对象的内容作为块对象传递，旁边的内联对象也可以允许出现在同一行，但是可以设置元素的宽高和属性。但并不是所有的浏览器都支持此属性，*IE是不识别的*，对内联元素使用该属性在IE下会触发layout，无法实现inline-block的效果，此时块元素依然是行布局
> 

**在IE下实现inline-block：**
- 先使用display：inline-block触发该元素，然后在定义display：inline；两个display要放在两个css中才有效果。
- 直接然块状元素设置display：inline；然后触发块状元素的layout（IE布局hasLayout为true）zoom：1；大多IE下的显示错误，就是源于
   hasLayout。