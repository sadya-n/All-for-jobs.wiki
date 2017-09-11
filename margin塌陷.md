****margin塌陷****
> css中存在一个margin collapse，即margin塌陷或者边界重叠。
>
> 对于上下两个并列的div块来说，上边的div的margin-bottom和下边块的margin-top会重叠取二者margin最大值作为显示间距，所以最好只设置每个快上下同一个方向的margin。
> 
> 对于嵌套关系的div中的顶部margin塌陷是因为如果外层div的父元素的padding值为0，那么内层子元素的margintop和bottom会传递给父元素；

**解决：**
* 父元素上加上overflow：hidden等使其成为BFC的属性；
* 把子元素的margin-top改为父元素的padding-top。
* 为父元素谈价border，此时父子元素并不是真正意义上的贴合。