# 第一课 CSS简介
## CSS概念
CSS 层叠样式表，又叫级联样式表，简称样式表
CSS文件后缀名为.css
CSS用于HTML文档中元素样式的定义

## 为什么需要CSS
使用CSS的目的就是让网页具有美观一致的页面

## 语法
CSS规则由两个主要的部分构成：选择器，以及一条或多条声明
选择器通常是您需要改变样式的HTML元素
每条声明由一个属性和一个值组成
属性是您希望希望设置的样式属性。每个属性有一个值。属性和值被冒号分开

# 第二课 CSS的引入方式
## 内联样式（行内样式）
要使用内联样式，你需要在相关的标签内使用样式属性。Style属性可以包含任何CSS属性
缺乏整体性和规划性，不利于维护，维护成本高

## 内部样式
当单个文档需要特殊的样式时，就应该使用内部样式表。你可以使用style标签在文档头部定义内部样式表
单个页面内的CSS代码具有统一性和规划性，便于维护，但是在多个页面之间容易混乱

## 外部样式（推荐）
当样式需要应用于很多页面时，外部样式表将是理想的选择。在使用外部样式表的情况下，你可以通过改变一个文件来改变整个站点的外观。每个页面使用link标签链接到样式表。link标签在文档的头部

# 第三课 选择器一
CSS语法规则由两个主要的部分构成：选择器，以及一条或多条声明（样式）
## 全局选择器
可以与任何元素匹配，优先级最低，一般做样式初始化

## 元素选择器
HTML文档中的元素，p、b、div、img等
标签选择器，选择的是页面上所有这种类型的标签，所以经常描述"共性"，无法描述某一个元素的"个性"

## 类选择器
规定用圆点来定义，针对你想要的所有标签使用，十分灵活
### class属性的特点
1、类选择器可以被多种标签使用
2、类名不能以数字开头
3、==同一个标签可以使用多个类选择器。用空格隔开==

# 第四课 选择器二
## ID选择器
针对某一个特定的标签来使用，只能使用一次。CSS中的ID选择器以#来定义
==ID是唯一的并且ID不能以数字开头==
ID选择器的优先级次最高

## 合并选择器
语法：选择器1,选择器2...{}
作用：提取共同的样式，减少重复代码

## 选择器的优先级
CSS中，权重用数字衡量
元素选择器的权重为：1
class选择器的权重为：10
id选择器的权重为：100
内联样式的权重为：1000
优先级从高到低：行内样式>ID选择器>类选择器>元素选择器

# 第五课 字体属性
CSS字体属性定义字体，颜色、大小、加粗、文字样式
## color
规定文本颜色

## font-size
设置文本的大小
能否管理文字的大小，在网页设计中是非常重要的。但是，你不能通过调整字体大小使段落看上去像标题，或者使标题看上去像段落

## font-weight
设置文本的粗细
1、bold：定义粗体字符
2、bolder：定义更粗的字符
3、lighter：定义更细的字符
4、100~900：定义由细到粗 400等于默认，700等于bold

## font-style
指定文本的字体样式
1、normal：默认值
2、italic：定义斜体字

## font-family
font-family属性指定一个元素的字体
每个值用逗号分开
如果字体名称包含空格，它必须加上引号

# 第六课 背景属性
CSS背景属性主要有以下几个：
1、background-color：设置背景颜色
2、background-image：设置背景图片
3、background-position：设置背景图片显示位置
4、background-repeat：设置背景图片如何填充
5、background-size：设置背景图片大小属性

## background-color属性
该属性设置背景颜色

## background-image属性
设置元素的背景图像
元素的背景是元素的总大小。包括填充和边界。默认情况下background-image属性放置在元素的左上角，如果图像不够大的话会在垂直和水平方向平铺图像，如果图像大小超过元素大小从图像的左上角显示元素大小的那部分

## background-repeat属性
该属性设置如何平铺背景图像
1、repeat：默认值
2、repeat-x：只向水平方向平铺
3、repeat-y：只向垂直方向平铺
4、no-repeat：不平铺

## background-size属性
该属性设置背景图像的大小
1、length：设置背景图片的宽度和高度，第一个值宽度，第二个值高度，如果只是设置一个，第二个值自动设置
2、percentage：计算相对位置区域的百分比，第一个值宽度，第二个值高度，如果只是设置一个，第二个值自动设置
3、cover：保持图片纵横比并将图片缩放成完全覆盖背景区域的最小大小
4、contain：保持图片的纵横比并将图片缩放成适合背景定位区域的最大大小

## background-position属性
该属性设置背景图像的起始位置，其默认值是：0% 0%
1、left top：左上角
2、left center：左中
3、left bottom：左下
4、right top：右上角
5、right center：右中
6、right bottom：右下
7、center top：中上
8、center center：中中
9、center bottom：中下
10、x% y%：第一个值是水平位置，第二个值是垂直位置，左上角是0% 0%，右下角是100% 100%。如果只指定了一个值，其他默认是50% 默认是0% 0%
11、xpos ypos：单位是像素

# 第七课 文本属性
## text-align
1、left：文本居左排列，默认值
2、right：把文本排列到右边
3、center：把文本排列到中间

## text-decoration
text-decoration属性规定添加到文本的修饰，下划线、上划线、删除线等
1、underline：定义下划线
2、overline：定义上划线
3、line-through：定义删除线

## text-transform
text-transform属性控制文本的大小写
1、captialize：定义每个单词开头大写
2、uppercase：定义全部大写字母
3、lowercase：定义全部小写字母

## text-indent
text-indent属性规定文本块中首行文本的缩进
负值是允许的。如果值是负值，将第一行左缩进

# 第八课 表格属性
使用CSS可以使HTML表格更美观
## 表格边框
指定CSS表格边框，使用border属性

## 折叠边框
border-collapse属性设置表格的边框是否被折叠成一个单一的边框或隔开

## 表格宽度和高度
width和height属性定义表格的宽度和高度

## 表格的文字对齐
表格中的文本对齐和垂直对齐属性
text-align属性设置水平对齐方式，向左，右，或中心
垂直对齐属性设置垂直对齐

## 表格填充
如果在表的内容中控制空格之间的边框，应使用td和th元素的填充属性

## 表格颜色
下面的例子指定边框的颜色，和th元素的文本和背景颜色

# 第九课 关系选择器
## 关系选择器
1、后代选择器
2、子代选择器
3、相邻兄弟选择器
4、通用兄弟选择器

## 后代选择器
### 定义
选择所有被E元素包含的F元素，中间用空格隔开
### 语法
E F{}
例如：ul li {}

## 子代选择器
### 定义
选择所有作为E元素的直接子元素F，对更深一层的元素不起作用，用>表示
### 语法
E>F{}
例如：div>a{}

## 相邻兄弟选择器
### 定义
选择紧跟E元素后的F元素，用加号表示，选择相邻的第一个兄弟元素
### 语法
E+F{}
例如：h1+p{}

## 通用兄弟选择器
### 定义
选择E元素之后的所有兄弟元素F，作用于多个元素，用~隔开
### 语法
E~F{}
例如：h1~p{}

# 第十课 CSS 盒子模型
## 概念
所有HTML元素可以看作盒子，在CSS中，"box model"这一属于是用来设计和布局时使用CSS盒模型本质上是一个盒子，封装周围的HTML元素，它包括：
外边距（margin）、边框（border）、内边距（padding）、实际内容（content）
1、margin：清楚边框外的区域，外边距是透明的
2、border：围绕在内边距和内容外的边框
3、padding：清除内容周围的区域，内边距是透明的（两个值：第一个上下 第二个左右）
4、content：盒子的内容，显示文本和图像
 如果把盒子模型看作是一个生活中的快递，那么内容部分等同于你买的实物，内边距等同于快递盒子中的泡沫，边框等同于快递盒子，外边距等同于两个快递盒子之间的距离

# 第十一课 CSS弹性盒子模型
## 定义
弹性模型是CSS3的一种新的布局模式
CSS3弹性盒是一种当页面需要适应不同的屏幕大小以及设备类型时确保元素拥有恰当的行为的布局方式，引入弹性盒布局模型的目的是提供一种更加有效的方式来对一个容器中的子元素进行排列、对齐和分配空白空间

## CSS3弹性盒内容
弹性盒子由弹性容器盒弹性子元素组成
弹性容器通过设置display属性的值为flex将其定义为弹性容器
弹性容器内包含了一个或者多个弹性子元素
==弹性容器外及弹性子元素内是正常渲染的。弹性盒子只定义了弹性子元素如何在弹性容器内布局==
==默认弹性盒里内容横向摆放==
## 父元素上的属性
### display属性
1、display:flex：开启弹性盒
2、display:flex：属性设置后子元素默认水平排列
### flex-direction属性
### 定义
flex-direction属性指定了弹性子元素在父容器中的位置
### 语法
1、row：横向从左到右排列，默认的排列方式
2、row-reverse：反转横向排列
3、column：纵向排列
4、column-reverse：反转纵向排列，从后往前排，最后一项排在最上面

### justify-content属性
### 定义
内容对齐属性应用在弹性容器上，把弹性项沿着弹性容器的主轴线对齐
### 语法
1、flex-start：弹性项目向行头紧挨着填充。这是个默认值。第一个弹性项的main-start外边距边线被放置在改行的main-start边线，而后续弹性项依次平齐摆放
2、flex-end：弹性项目向行尾紧挨着填充，第一个弹性项的main-end外边距边线被放置在该行的mian-end边线，而后续弹性项依次平齐摆放
3、center：弹性项目居中紧挨着填充。

## 子元素上的属性
### flex-grow（flex）
flex-grow(flex)根据弹性盒子元素所设置的扩展因子作为比率来分配剩余空间
默认为0，即如果存在剩余空间，也不放大
如果只有一个子元素设置，那么按扩展因子转化的百分比对其分配剩余空间。0.1即10%，1即100%，超出算作100%

# 第十二课 文档流
文档流是文档中可显示对象在排列时所占用的位置/空间
例如块元素自上而下摆放，内联元素，从左到右摆放
标准流里面的限制非常多，导致很多页面效果无法实现
1、高矮不齐，底边对齐
2、空白折叠现象：
	1、无论多少个空格、换行、tab，都会折叠为一个空格
	2、如果我们想让img标签之间没有空隙，必须紧密连接
## 文档流产生的问题
### 高矮不齐，底边对齐
例如：span和img同时出现

### 空格折叠
无论在文本中出现了多少个重复的空格，在网页中都只会显示一个空格

### 元素无空隙
横向摆放的元素之间

### 脱离文档流
是一个元素脱离标准文档流有三种方式：
1、浮动
2、绝对定位
3、固定定位

# 第十三课 浮动
## 浮动的定义
float属性定义元素在哪个方向浮动，任何元素都可以浮动
1、left：元素向左浮动
2、right：元素向右浮动

## 浮动的原理
1、浮动以后使元素脱离了文档流
2、浮动只有左右浮动，没有上下浮动

## 元素向左浮动
脱离文档流之后，元素相当于在页面上增加一个浮层来放置内容。此时可以理解为有两层页面，一层是底层的原页面，一层是脱离文档流的上层页面，所以会出现折叠现象

## 当容器不足时
当容器不足时横向摆放内容时候，会在下一行摆放

# 第十四课 清除浮动
## 浮动副作用
当元素设置float浮动后，该元素就会脱离文档流并向左/向右浮动，
1、==浮动元素会造成父元素高度塌陷，即父元素高度为零==
2、后续元素会受到影响

## 清除浮动
当父元素出现塌陷时，对布局是不利的，所以我们必须清除副作用，解决方案如下：
1、父元素设置高度
2、受影响的元素增加clear属性
3、overflow清除浮动
4、伪对象方式

### 父元素设置高度
如果父元素高度塌陷，可以给父元素设置高度，撑开元素本身大小

### overflow清除浮动
如果有父级塌陷，并且同级元素也收到了影响，可以使用overflow清除浮动
这种情况下，父布局不能设置高度
父级标签的样式里面加：overflow：hidden；

### 伪对象方式
如果有父级塌陷，并且同级元素也收到了影响，还可以使用伪对象方式处理
为父标签添加伪类after，设置空的内容，并且使用clear：both；
这种情况下，父布局不能设置高度

# 第十五课 定位
## 定义
position属性指定了元素的定义类型
1、relative：相对定位
2、absolute：绝对定位
3、fixed：固定定位
其中，绝对定位和固定定位会脱离文档流
设置定位之后：可以使用四个方向值进行调整位置：left、top、right、bottom

## 相对定位
relative且使用left、top、right、bottom来定位

## 绝对定位
absolute且使用left、top、right、bottom来定位
绝对定位脱离了文档流

## 固定定位
同上,固定定位也会脱离文档流
固定定位会随着页面滚动一起挪动

### 温馨提示
设置定位之后，相对定位和绝对定位他是相对于具有定位的父级元素进行位置调整，如果父级元素不存在定位，则继续向上逐级寻找，直到顶层文档

## Z-index
z-index属性设置元素的堆叠顺序。拥有更高堆叠顺序的元素总是会处于堆叠顺序较低的元素的前面
相当于z轴

# 第十六课 CSS3新特性
## 圆角
使用CSS 3 中border-radius属性，你可以给任何元素制作圆角
border-radius属性，可以使用以下规则：
1、四个值：第一个值为左上角，第二个值为右上角，第三个值为右下角，第四个值为左下角
2、三个值：第一个值为左上角，第二个值为右上角和左下角，第三个值为右下角
3、两个值：第一个值为左上角与右下角，第二个值为右上角与左下角
4、一个值：四个圆角值相同

## 阴影
box-shadow向框添加一个或多个阴影：
1、h-shadow：必选，水平阴影的位置
2、v-shadow：必选，垂直阴影的位置
3、blur：可选，模糊距离
4、color：可选，阴影的颜色

# 第十七课 动画
动画是使元素从一种样式逐渐变化为另一种样式的效果
您可以改变任意多的样式任意多的次数
请用百分比来规定变化发生的时间，或用关键词from和to，等同于0%和100%
0%是动画的开始，100%是动画的完成

## @keyframes创建动画
使用@keyframes规则，你可以创建动画
@keyframes name{
	from|0%{
		css样式
	}
	percent{
		css样式
	}
	to|100%{
		css样式
	}
}
name：动画名称，开发人员自己命名；
percent：为百分比值，可以添加多个百分比值；

## animation的执行
animation：name duration timing-function delay iteration-count direction
1、name：设置动画的名称
2、duration：设置动画的持续时间
3、timing-function：设置动画效果的速率
4、delay：设置动画的开始时间
5、iteration-count：设置动画循环的次数，infinite为无限次数的循环
6、direction：设置动画播放的方向
7、animation-play-state：控制动画播放的状态，running代表播放数，paused代表停止播放

### timing-function
1、ease：逐渐变慢
2、linear：匀速
3、ease-in：加速
4、ease-out：减速
5、ease-in-out：先加速后减速

### direction
1、normal：默认值为normal表示向前播放
2、alternate：动画播放在第偶数次向前播放，第奇数次向反方向播放

### 播放动画
需要将animation-play-state属性改为running

### 呼吸效果

# 第十八课 媒体查询
媒体查询能使页面在不同的终端设备下达到不同的效果
媒体查询会根据设备的大小自动识别加载不同的样式

## 设置meta标签
使用设备的宽度作为视图宽度并禁止初始的缩放。在head标签里加入这个meta标签

==meta name="viewport" content="width=device-width, initial-scale=1.0,maximum-scale=1,user-scalable=no"==
### 参数解释
1、width=device-width：宽度等于当前设备的宽度
2、initial-scale：初始的缩放比例（默认设置为1.0）
3、maximum-scale：允许用户缩放到最大比例（默认设置为1.0）
4、user-scalable：用户是否可以手动缩放（默认设置为no）

## 媒体查询语法
@media screen and (max-width:768px){
	/* 设备小于768px加载样式*/
	body{
		background-color:red;
	}
}
@media screen and (max-width:992px) and (min-width:768px){
	/* 设备小于992px大于768px的加载样式*/
	body{
		background-color:pink;
	}
}
@media screen and (min-width:992px){
	/* 设备大于992px的加载样式*/
	body{
		background-color:green;
	}
}

# 第十九课 雪碧图
CSS Sprite也叫CSS精灵图、CSS雪碧图，是一种网页图片应用处理方式。它允许你将一个页面涉及到的所有零星图片都包含到一张大图中去

## 优点
1、减少图片的字节
2、减少网页的http请求，从而大大的提高页面的性能

## 原理
1、通过background-image引入背景图片
2、通过background-position把背景图片移动到自己需要的位置

# 第二十课 字体图标
我们经常会用到一些图标。但是我们在使用这些图标时，往往会遇到失真的情况，而且图片数量很多的话，页面加载就会越慢。所以，我们可以使用字体图标的方式来显示图标，既解决了失真问题，也解决了图片占用资源的问题。
常用字体图标库：[阿里字体图标库](https://iconfont.cn/)

## 优点
1、轻量性：加载速度快，减少http请求
2、灵活性：可以利用CSS设置大小颜色等
3、兼容性：网页字体支持所有现代浏览器，包括IE低版本

## 使用字体图标
1、注册账号并登录
2、选取图标或搜索图标
3、添加购物车
4、下载代码
5、选择font-class引用

# 第二十一课 滑动门
在网页中经常会见到这样一种导航效果，因为使用频率广泛，所以广大的程序员给它起了一个名字，叫做滑动门。在学习滑动门之前，首先你要了解什么是滑动门

## 具体实现
看文件
其中有.slide ul li:hover > .slide-list用于鼠标悬浮在li上时，控制滑动门出现

# 第二十二课 跳动的心_绘制心形
## 绘制心形思路
我们先将心分割为下列三个部分，一个正方形和两个半圆形
为了减少DOM元素，我们可以通过:before与:after两个伪元素
将心旋转45度，就可以得到一颗心

# 第二十三课 跳动的心_心心跳动
让心跳动起来，可以使用CSS3动画实现，利用缩放实现跳动
我们可以在添加一些阴影效果，让"心"看起来更美观

# 第二十四课 火柴人
<!DOCTYPE html>

<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta http-equiv="X-UA-Compatible" content="IE=edge">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Document</title>

    <style>

  

        body{

            background-color: #000;

        }

  

        .container{

            height: 300px;

            width: 300px;

            margin: 50px;

        }

  

        .person{

            position: absolute;

            left: 150px;

            top:160px;

            animation: sprint 3s infinite ease-in;

        }

  

        .head{

            position: absolute;

            width: 30px;

            height: 30px;

            border: 5px solid #fff;

            border-radius: 50%;

            top:-30px;

            left:  -6px;

            animation:  bob 2s infinite alternate;

        }

  

        .torso{

            width: 0;

            height: 60px;

            border-left: 5px solid #fff;

            position: absolute;

            left: 0;

            top:15px;

        }

  

        .person .part{

            position: absolute;

            left: 0;

            top: 75px;

        }

  

        .person .part.arm{

            width: 40px;

            height: 45px;

            border-left: 5px solid #fff;

            border-bottom: 5px solid #fff;

            position: absolute;

            top: 15px;

            right: 300px;

            transform-origin: 0% 0% 0px;

            animation: pump 1s infinite ease-in-out;

        }

  

        .person .part.arm.one{

            transform: rotate3d(0,0,1,80deg);

        }

  

        .person .part.arm.two{

            transform: rotate3d(0,0,1,-80deg);

            animation-delay: 0.5s;

        }

  

        .person .part.leg{

            height: 60px;

            width: 60px;

            border-right: 5px solid #fff;

            border-top: 5px solid #fff;

            transform-origin: 0% 0% 0px;

            animation: run 1s infinite ease-in;

        }

  

        .person .part.leg.one{

            transform: rotate3d(0,0,1,100deg);

        }

  

        .person .part.leg.two{

            transform: rotate3d(0,0,1,10deg);

            animation-delay: 0.5s;

        }

  

        /* 头部动起来 */

        @keyframes bob{

            0%{

                transform: rotate3d(0,0,1,5deg);

            }

            25%{

                transform: rotate3d(0,0,1,-30deg) skew(15deg,0deg);

            }

            50%{

                transform: rotate3d(0,0,1,5deg);

            }

            75%{

                transform: rotate3d(0,0,1,-30deg) skew(15deg,0deg);

            }

            100%{

                transform: rotate3d(0,0,1,20deg) skew(-15deg,0deg);

            }

        }

  

        /* 胳膊摆动 */

        @keyframes pump{

            0%{

                transform: rotate3d(0,0,1,80deg);

            }

            50%{

                transform: rotate3d(0,0,1,-70deg);

            }

            100%{

                transform: rotate3d(0,0,1,80deg);

            }

        }

  

        /* 腿跑起来 */

        @keyframes run{

            0%{

                transform: rotate3d(0,0,1,-5deg);

            }

            50%{

                transform: rotate3d(0,0,1,150deg);

            }

            100%{

                transform: rotate3d(0,0,1,-5deg);

            }

        }

  

        /* 让人物向前跑起来 */

        @keyframes sprint{

            0%{

                transform: translate(-200px,0px);

            }

            100%{

                transform: translate(1800px,0px);

            }

        }

    </style>

</head>

<body>

  

    <!-- 火柴人结构 -->

    <div class="container">

        <div class="person">

            <div class="head"></div>

            <div class="part arm one"></div>

            <div class="part arm two"></div>

            <div class="torso"></div>

            <div class="part leg one"></div>

            <div class="part leg two"></div>

        </div>

    </div>

</body>

</html>

# 第二十五课 Git简介与安装
本节课讲解目的：可以让别人访问我们的网页（部署到公网）
1、付费解决方案：阿里云、腾讯云
2、免费解决方案：GitHub平台、[gitee](https://gitee.com/)
实现网页的托管的前置条件：能将网页代码上传到平台中
## Git简介
Git是什么？
Git目前是世界上最先进的分布式版本控制系统

## Git安装
[Git官网](https://git-scm.com/)

