****flex弹性盒模型****
> 提供一个更加有效的方式来布置，对齐和分布在容器之间的各项内容，即使他们的大小是未知的或是动态变化的。让容器有能力来改变项目的宽高以填满可用空间且与方向无关。设置父元素为display：flex | inline-flex；

* flex-direction：设置子元素在父元素中的方向，row,row-reverse,column,column-reverse;
* flex-wrap:设置子元素超出时是否换行，now-wrap不换行；wrap：自动换行；wrap-reverse；反转换行。
* flex-flow：[Flex-direction Flex-wrap];
* justify-content:水平对齐方式，flex-start左对齐，flex-end右对齐，center居中，space-between两端对齐，space-around环绕对齐。
* align-items:垂直对齐方式，flex-start上对齐，flex-end下对齐，center居中，baseline：与基线对齐，strench：拉伸
子元素：
* flex：[flex-grow,flex-shrink,flex-basis],扩展比率，收缩比率，默认基准值
* align-self：设置该元素在垂直方向上的对齐方式
