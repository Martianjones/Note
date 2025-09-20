# 第一课 JavaScript简介
## JavaScript介绍
JavaScript是一种轻量级的脚本语言。所谓“脚本语言”，指的是它不具备开发操作系统的能力，而是只用来编写控制其他大型应用程序额“脚本”。
JavaScript是一种嵌入式语言。它本身提供的核心语法不算很多

## 为什么学习JavaScript
1、操控浏览器的能力
2、广泛的使用领域
3、易学性

## JavaScript与ECMA Script的关系
EMCA Script和JavaScript的关系是，前者是后者的规格，后者是前者的一种实现。在日常场合，这两个词是可以互换的。

## JavaScript版本
略

# 第二课 JavaScript语句、标识符
## 语句
JavaScript程序的单位是行（line），也就是一行一行地执行。一般情况下，每一行就是一个语句
语句以分号结尾，一个分号就表示一个语句结束

## 标识符
标识符（identifier）指的是用来识别各种值得合法名称。最常见得标识符就是变量名
标识符是由：字母、美元符号、下划线和数字组成，其中数字不能开头

## JavaScript保留关键字
保留关键字无法被作为标识符使用

# 第三课 变量
### 变量的重新赋值
例如：var number = 10; number = 20;

## 变量提升
JavaScript引擎的工作方式是，先解析代码，获取所有被声明的变量，然后再一行一行地运行。这造成的结果，就是所有的变量的声明语句，都会被提升到代码的头部，这就叫做变量提升。

# 第四课 JavaScript引入到文件
## 嵌入到HTML文件中
在HTML文件的body中插入script脚本

## 引入本地独立JS文件
使用script中的属性src来引入js文件

## 引入网络来源文件
使用script中的属性src，写入网络地址来引入js文件

# 第五课 JavaScript注释与常见输出方式
## JavaScript注释
源码中注释是不被引擎所解释的，它的作用是对代码进行解释。JavaScript提供两种注释的写法：一种是单行注释，用//起头；另一种是多行注释，放在/和/之间
嵌入在HTML文件中的注释
==快速注释快捷键：ctrl + /==

## JavaScript输出方式
JavaScript有很多种输出方式，都可以让我们更直观的看到程序运行的结果
1、alert：在浏览器中弹出一个对话框，然后把要输出的内容展示出来，alert都是把要输出的内容首先转换为字符串然后在输出的
2、document.write：在网页内输出内容
3、console.log()：在控制台输出内容

# 第六课 数据类型

## 数据类型分类 
JavaScript语言的每一个值，都属于某一种数据类型。JavaScript的数据类型，共有六种。（ES6又新增了七种Symbol类型的值和第八种BigInt类型，当前课程暂不涉及）

### 原始类型（基础类型）
数值、字符串、布尔值

## 合成类型（复合类型）
对象：因为一个对象往往是多个原始类型的值的合成，可以看作是一个存放各种值得容器

## 特殊值
undefined和null

# 第七课 type of运算符
JavaScript有三种方法，可以确定一个值到底是什么类型。而我们现在需要接触到得就是typeof
1、数字返回类型number
2、字符串返回类型string
3、布尔值返回boolean
4、对象返回object，可以返回object的情况有很多，数组也算是一种

## null和undefined的区别
null和undefined都可以表示“没有”，含义非常相似。将一个变量赋值为undefined或null，老师说，语法效果几乎没区别。其存在与历史原因有关。
null：一般代表对象为空
undefined：一般代表数值为空

# 第八课 运算符之算术运算符
## 加减乘除运算符
加减乘除运算符就是基本的数学运算符效果

## 余数运算符
余数运算符是比较常用的，因为在逻辑思维上寻找规律，余数运算符是很好用的

## 自减和自增运算符
自增和自减运算符，是一元运算符，只需要一个运算子。它们的作用是将运算子首先转为数值，然后加上1或减去1
==自增和自减运算符有一个需要注意的地方，就是放在变量之后，会先返回变量操作前的值，再进行自增/自减操作；放在变量之前，会先进行自增/自减操作，再返回变量操作后的值。==

# 第九课 运算符之赋值运算符
赋值运算符用于给变量赋值
最常见的赋值运算符，当然就是等号(=)
赋值运算符还可以与其他运算符结合，形成变体，例如：
 1、 x *= y 等同于 x= x*y
 2、x /=y 等同于 x=x/y
 3、x %= y 等同于x= x%y

# 第十课 运算符之比较运算符
比较运算符用于比较两个值的大小，然后返回一个布尔值，表示是否满足指定的条件。
JavaScript一共提供了8个比较运算符
1、<：小于运算符
2、>：大于运算符
3、<=：小于或等于运算符
4、>=：大于或等于运算符
5、== ：相等运算符
6、=== ：严格相等运算符
7、!=：不相等运算符
8、!== ：严格不相等运算符

### === 与 == 的区别

== ：判断值是否相等 === ：判断值和类型是否都相等

# 第十一课 运算符之布尔运算符
## 取反运算符(!)
### 布尔值取反
!true == false、!false == true

### 非布尔值取反
对于非布尔值，取反运算符会将其转为布尔值。可以这样记忆，undefined、null、false、0、NaN、空字符串('')这六个值取反后为true，其他值都为false

## 且运算符（&&）
多个条件都要满足

## 或运算符（||）
满足一个条件即可

# 第十二课 条件语句之 if语句
if结构先判断一个表达式的布尔值，然后根据布尔值的真伪，执行不同的语句。所谓布尔值，指的是JavaScript的两个特殊值，true表示真，false表示伪。
## if语句语法规范
if(布尔值){
	语句；
}
需要注意的是，“布尔值”往往由一个条件表达式产生的，必须放在圆括号中
if后面的表达式之中，不要混淆赋值表达式（=）、严格相等运算符（ === ）和相等运算符（ == ）。尤其是赋值表达式不具有比较作用。

# 第十三课 条件语句之if...else
## if...else基本结构
if代码块后面，还可以跟一个else代码块，表示不满足条件时，所要执行的代码。

## 多个if...else连接
对同一个变量进行多次判断时，多个if...else语句可以连写在一起。

## if...else嵌套
else代码块总是与自己最近的那个if语句配对

# 第十四课 条件语句之switch
多个if...else连在一起使用的时候，可以转为使用更方便的switch结构
swtich(变量){case "条件":break; case "条件":break; case "条件":break;}
需要注意的是，每个case代码块内部的break语句不能少，否则会接下去执行下一个case代码块，而不是跳出switch结构。

# 第十五课 三元运算符
JavaScript还有一个三元运算符（即该运算符需要三个运算子），也可以用于逻辑判断
（条件）?表达式1:表达式2;
这个三元运算符可以被视为if...else...的简写形式，因此可以用于多种场合。

# 第十六课 循环语句之for
循环语句用于重复执行某个操作
for语句就是循环命令，可以指定循环的起点、终点和终止条件。它的格式如下：
for(初始化表达式;条件;迭代因子){语句;}
for语句后面的括号里面，有三个表达式：
1、初始化表达式：确定循环变量的初始值，只在循环开始时执行一次。
2、布尔表达式：每轮循环开始时，都要执行这个条件表达式，只有值为真，才继续进行循环。
3、迭代因子：每轮循环的最后一个操作，同城用来递增循环变量

for语句中的三个表达式，可以省略任何一个，也可以全部省略。
==如果三个都省略，结构就导致了一个无限循环（死循环）==

# 第十七课 for循环语句实操
## 循环输出1~100之间数字的和
## 循环输出1000以内的奇数
## 打印九九乘法表

# 第十八课 循环语句之while
while语句包括一个循环条件和一段代码块，只要条件为真，就不断循环执行代码块。
while(条件){语句;}
==任意的for循环体都可以用while循环体表示==

# 第十九课 break语句与continue语句
break语句和continue语句都具有跳转作用，可以让代码不按既有的顺序执行

## break
break语句用于跳出代码块或循环，==在三元运算符中无法使用==

## continue
continue语句用于立即终止本轮循环，返回循环结构的头部，开始下一轮循环
==在三元运算符中无法使用==

# 第二十课 字符串
字符串就是零个或多个排在一起的字符，放在单引号或双引号之中
单引号字符串的内部，可以使用双引号。双引号字符串的内部，可以使用单引号
如果要在单引号字符串的内部，使用单引号，就必须在内部的单引号前面加上反斜杠，用来转义。双引号字符串内部使用双引号，也是如此
==字符串默认只能写在一行内，分成多行将会报错==
如果长字符串必须分成多行，可以在每一行的尾部使用反斜杠

## length属性
length属性返回字符串的长度，该属性也是无法改变的

# 第二十一课 字符串方法
## charAt()
charAt方法返回指定位置的字符，==参数是从0开始编号的==
如果参数为负数，或大于等于字符串的长度，charAt返回空字符串

## concat()
concat方法用于连接两个字符串，返回一个新字符串，不改变原字符串
该方法可以接受多个参数，即两个以上字符串连接在一起
concat方法可以把数据转化为字符串
若是数据和字符串使用加号连接则数据会转化为一个新的字符串与其相连接

## substring()
substring方法用于从原字符串去除子字符串并返回，不改变原字符串。它的第一个参数表示子字符串的开始位置，第二个位置表示结束位置（返回结果不含该位置），==字符串从0开始编号==
如果省略第二个参数，则表示子字符串一直到原字符串的结束
如果第一个参数大于第二个参数，substring方法会==自动更换两个参数的位置==
如果参数是负数，substring方法会==自动将负数转为0==

## substr
substr方法用于从原字符串取出字符串并返回，不改变原字符串吗，跟substring方法的作用相同
substr方法的第一个参数是子字符串的开始位置（从0开始计算），第二个参数是子字符串的长度
如果==省略第二个参数，则表示子字符串一直到原字符串的结束==
如果==第一个参数是负数，表示倒数计算的字符位置==。如果==第二个参数是负数，将被自动转为0，因此会返回空字符串==

## indexOf()
indexOf方法用于确定一个字符串在另一个字符串中第一次出现的位置，返回结果是匹配开始的位置。如果返回-1，就表示不匹配
==indexOf方法还可以接受第二个参数，表示从该位置开始向后匹配==

## trim()
trim方法用于==去除字符串两端的空格==，返回一个新字符串，不改变原字符串
该方法去除的不仅是空格，还包括制表符(\t、\v)、换行符(\n)和回车符(\r)
ES6扩展方法，trimEnd()和trimStart()方法
1、trimEnd：将字符串后端的空格去除
2、trimStart：将字符串前端的空格去除

## split()
split方法按照给定规则分割字符串，返回一个由分割出来的子字符串组成的数组
==如果分割规则为空字符串，则返回数组的成员是原字符串的每一个字符。==
==如果省略参数，则返回数组的唯一成员就是原字符串==
split方法还可以接受第二个参数，==限定返回数组的最大成员数。==

# 第二十二课 数组
数组是按次序排列的一组值。每个值的位置都有编号（从0开始），整个数组用方括号表示。
两端的方括号是数组的标志。sxt是0号位置，baizhan是1号位置，it是2号位置。（位置也被称为下标）
除了在定义时赋值，数组也可以先定义后赋值。
任何类型的数据，都可以放入数组
如果数组的元素还是数组，就形成了多维数组

## length属性
数组的length属性，返回数组的成员数量

## 数组的遍历
数组遍历可以考虑使用for循环或while循环
==for...in遍历数组==
var a = ['sxt','baizhan','it'];
for (var i in a){
	console.log(a[i]);
}

# 第二十三课 数组方法
## 静态方法Array.isArray()
Array.isArray方法返回一个布尔值，表示参数是否为数组。它可以弥补typeof运算符的不足
==string类型算作string不算做数组==

## 数组方法push()/pop()
push方法用于在数组的末端添加一个或多个元素，并返回添加新元素后的数组长度。
该方法会改版原数组
pop方法用于删除数组的最后一个元素，并返回该元素。
该方法会改变原数组

## 数组方法shift()/unshift()
shift方法用于删除数组的第一个元素，并返回该元素。
该方法会改变原数组
==shift方法可以遍历并清空一个数组==
unshift方法用于在数组的第一个位置添加元素，并返回添加新元素后的数组长度。
该方法会改变原数组
unshift方法可以接受多个参数，这些参数都会添加到目标数组头部

## 数组方法join()
join方法==以指定参数作为分隔符，将所有数组成员连接为一个字符串返回==。如果不提供参数，==默认用逗号分隔==
如果数组成员时undefined或null或空位，会被转成空字符串
==数组的join配合字符串的split可以实现数组于字符串的互换==

## 数组方法concat()
concat方法用于多个数组的合并。它将新数组的成员，添加到原数组成员的后部，然后返回一个新数组，原数组不变
除了数组作为参数，concat也接受其他类型的值作为参数，添加到目标数组尾部
### 应用场景
上拉加载，合并数据

## 数组方法reverse()
reverse方法用于点到排列数组元素，返回改变后的数组。注意，该方法将改变原数组
==实现一个字符串反转排列==
var str = "hello";
str.split("").reverse().join("");

## 数组方法indexOf()
indexOf方法返回给定元素在数组中第一次出现的位置，如果没有出现则返回-1
indexOf方法还可以接受第二个参数，表示搜索的开始位置

# 第二十四课 函数
函数是一段可以反复调用的代码块
## 函数的声明
function命令：function命令声明的代码区块，就是一个函数。
function命令后面是函数名，函数名后面是一对圆括号，里面是传入函数的参数。函数体放在大括号里面。
function print(s){
	console.log(s);
}

## 函数名的提升
JavaScript引擎将函数名视同变量名，所以采用function命令声明函数时，整个函数会像变量声明一样，被提升到代码头部

## 函数参数
函数运行的时候，有时需要提供外部数据，不同的外部数据会得到不同的结果，这种外部数据就叫参数

## 函数返回值
JavaScript函数提供两个接口实现与外界的交互，其中参数作为入口，接受外界信息；返回值作为出口，把运算结果反馈给外界
return后面不能再添加任何代码，因为不会执行

# 第二十五课 对象概述
什么是对象？对象是JavaScript语言的核心概念，也是最重要的数据类型
简单说，对象就是一组“键值对”的集合，是一种无需的复合数据集合
对象的每一个键名又称为“属性”，它的“键值”可以实任何数据类型。==如果一个属性的值为函数，通常把这个属性称为“方法”，它可以像函数那样调用==
==如果属性的值还是一个对象，就形成了链式引用==

# 第二十六课 Math对象
Math是JavaScript的原生对象，提供各种数学功能

## Math.abs()
Math.abs方法返回参数值的绝对值

## Math.max(),Max.min()
Math.max方法返回参数之中的最大的那个值,Math.min返回最小的那个值.如果参数为空,Math.min返回infinity,Math.max返回-infinity.

## Math.floor(),Math.ceil()
Math.floor方法返回小于参数值的最大整数
Math.ceil方法返回大于参数值的最小整数

## Math.random()
Math.random()返回0到1之间的一个伪随机数,可能等于0,但是一定小于1
任意范围的随机数生成函数如下

# 第二十七课 Date对象
Date对象是JavaScript原生的时间库.它以1970年1月1日00:00:00作为时间的零点，可以表示的时间范围是前后各1亿天（单位为毫秒）

## Date.now()
Date.now方法返回当前时间距离时间零点的毫秒数,相当于Unix时间戳乘以1000

## 时间戳
时间戳是指格林威治时间1970年01月01日00时00分00秒(北京时间1970年01月01日08时00分00秒)起至现在的总秒数.
格林威治和北京时间就是时区的不同
Unix时20世纪70年代初出现的一个操作系统,Unix人喂1970年1月1日0点时时间纪元.JavaScript也就遵循了这一约束
Date对象提供了一系列get * 方法,用来获取实例对象某个方面的值

### 实例方法get类
1.getTime():返回实例距离1970年1月1日00:00:00的毫秒数
2.getDate():返回实例对象对应每个月的几号(从1开始)
3.getDay():返回星期几,星期日为0,星期一为1,依次类推
4.getYear():返回距离1900的年数
5.getFullYear():返回四位的年份
6.getMonth():返回月份(0表示1月,11表示12月)
7.getHours():返回小时(0-23)
8.getMilliseconds():返回毫秒(0-999)
9.getMinutes():返回分钟(0-59)
10.getSeconds():返回秒(0-59)

# 第二十八课 DOM 概述
DOM 是JavaScript操作网页的接口，全称为“文档对象模型”。它的作用是将网页转为一个JavaScript对象，从而可以用脚本进行各种操作
浏览器会根据DOM模型，将结构化文档HTML解析成一系列的节点，再由这些节点组成一个树状结构。所有的节点和最终的树状结构，都有规范的对外接口
DOM只是一个接口规范，可以用各种语言实现。所以严格地说，DOM不是JavaScript语法的一部分，但是DOM操作是JavaScript最常见的任务，离开了DOM，JavaScript就无法控制网页。另一方面，JavaScript也是最常用于DOM操作的语言

## 节点
DOM的最小组成单元叫做节点。文档的树形结构，就是由各种不同类型的节点组成。每个节点可以看作是文档树的一片叶子，节点的类型有七种：
1、Document：整个文档书的顶层节点
2、DocumentType：doctype标签
3、Element：网页的各种HTML标签
4、Attribute：网页元素的属性（比如class=“right”）
5、Text：标签之间或标签包含的文本
6、Comment：注释
7、DocumentFragment：文档的片段

## 节点树
一个文档的所有节点，按照所在的层级，可以抽象成一种树状结构。这种树状结构就是DOM树。它有一个顶层节点，下一层都是顶层节点的子节点，然后子节点又有自己的子节点，就这样层层衍生出一个金字塔结构，倒过来就像一个树
浏览器原生提供document节点，代表整个文档
除了根节点，其他节点都有三种层级关系：
1、父节点关系：直接的那个上级节点
2、子节点关系：直接的下级节点
3、同级节点关系：拥有同一个父节点的节点

## Node.nodeType属性
不同节点的nodeType属性值和对应的常量如下：
1、文档节点：9，对应常量Node.DOCUMENT_NODE
2、元素节点：1，对应常量Node.ELEMENT_NODE
3、属性节点：2，对应常量Node.ATTRIBUTE_NODE
4、文本节点：3，对应常量Node.TEXT_NODE
5、文档片断节点：11，对应常量Node.DOCUMENT_FRAGMENT_NODE

# 第二十九课 Document对象_方法/获取元素
## document.getElementsByTagName()
document.getElementsByTagName方法搜索HTML标签名，返回符合条件的元素。它的返回值是一个类似数组对象（HTMLCollection实例），可以实时反映HTML文档的变化。如果没有任何匹配的元素，就返回一个空集。
==可以通过innerHTML来修改里面的值==
==HTML中的内容一定要写在Script前面==

## document.getElementsByClassName()
document.getElementsByClassName方法返回一个类似数组的对象（HTMLCollection实例），包括了所有class名字符合指定条件的元素，元素的变化实时反映在返回结果中
由于class是保留字，所以JavaScript一律使用className表示CSS的class
参数可以实多个class，他们之间使用空格分隔

## document.getElementsByName()
方法用于选择拥有name属性的HTML元素，返回一个类似数组的对象（NodeList实例），因为name属性相同的元素可能不止一个

## document.getElementById()
document.getElementById方法返回匹配指定id属性的元素节点。如果没有发现匹配的节点，则返回null。需要注意，该方法的参数是大小写敏感的。比如，如果某个节点的id属性是main，那么参数使用Main将返回null

## document.querySelector()
document.querySelector方法接受一个CSS选择器作为参数，返回匹配该选择器的元素节点。如果有多个节点满足匹配条件，则返回第一个匹配的节点。如果没有发现匹配的节点，则返回null
如果是ID则加#号，如果是Class则加.
# 第三十课 document对象——方法/创建元素
## document.createElement()
document.createElement方法用来生成元素节点，并返回该节点
==此方法用于创建元素例如p、div、form等==
## document.createTextNode()
document.createTextNode方法用来生成文本节点，并返回该节点。它的参数是文本节点的内容
==此方法用于创建文本text例如内容文本==
## document.createAttribute()
document.createAttribute方法生成一个新的属性节点，并返回它
==此方法用于创建属性例如id、class等==

# 第三十一课 Element对象_属性
Element对象对应网页的HTML元素。每一个HTML元素，在DOM树上都会转化成一个Element节点对象（以下简称元素节点）
## Element.id
Element.id属性返回指定元素的id属性，该属性可读写

## Element.className
className属性用来读写当前元素节点的class属性。它的值是一个字符串，每个class之间用空格分割

## Element.classList
classList对象有下列方法:
1、add()：增加一个class
2、remove()：移除一个class
3、contains()：检查当前元素是否包含某个class
4、toggle()：将某个class移入或移出当前元素

## Element.innerHTML
Element.innerHTML属性返回一个字符串，等同于该元素包含的所有HTML代码。该属性可读写，常用来设置某个节点的内容。它能改写所有元素节点的内容，包括HTML和body元素

## Element.innerText
innerText和innerHTML类似，不同的是innerText无法识别元素，会直接渲染成字符串

### 重要提示
innerHTML可以识别标签，innerText会把标签识别成一个字符串

# 第三十二课 Element获取元素位置
1、clientHeight：获取元素高度包括padding部分，但是不包括border、margin
2、clientWidth：获取元素宽度包括padding部分，但是不包括border、margin
3、scrollHeight：元素总高度,包括padding,不包括border、margin包括溢出的不可见内容
4、scrollWidth：元素总宽度,包括padding,不包括border、margin包括溢出的不可见内容
5、scrollLeft：元素的水平滚动条向右滚动的像素数量
6、scrollTop：元素的垂直滚动条向下滚动的像素数量
7、offsetHeight：元素的CSS垂直高度(像素),包括padding、border和元素本身高度
8、offsetWidth：元素的CSS垂直高度(像素),包括padding、border和元素本身高度
9、offsetLeft：到定位父级左边界的间距
10、offsetTop：到定位父级上边界的间距

## Element.clientHeight，Element.clientWidth
clientHeight属性返回一个整数值，表示元素节点的CSS高度(单位像素)，只对块级元素生效，对于行内元素返回0.如果块级元素没有设置CSS高度，则返回实际高度
除了元素本身的高度，它还包括padding部分，但是不包括border、margin。如果有水平滚动条，还要减去水平滚动条的高度。注意，这个值始终是整数，如果是小数会被四舍五入。
clienWidth属性返回CSS宽度，同样支队块级元素有效，也是只包括元素本身的宽度和padding，如果有垂直滚动条，还要减去垂直滚动条的宽度。
document.documentElement的clientHeight属性，返回当前视口的高度。document.body的高度则是网页的实际高度.

## Element.scrollHeight,Element.scrollWidth
Element.scrollHeight属性返回一个整数值,表示当前元素的总高度,它包括padding,但是不包括boreder,margin以及水平滚动条的高度
ELement.scrollWidth属性表示当前元素的总宽度,其他地方斗鱼scrollHeight属性类似.这两个属性只读,整张网页的总高度可以从document.documentElement或document.body上读取

## Element.scrollLeft,Element.scrollTop
Element.scrollLeft属性表示当前元素的水平滚动条向右侧滚动的像素数量,Element.scrollTop属性表示当前元素的垂直滚动条向下滚动的像素数量.对于哪些没有滚动条的网页元素,这两个属性总是等于0
如果要查看整张网页的水平的和垂直的滚动距离,要从document.documentElement元素上读取

## Element.offsetHeight,Element.offsetWidth
Element.offsetHeight属性返回一个整数,表示元素的CSS垂直高度,包括元素本身的高度,padding和border,以及水平滚动条的高度
Element.offsetWidth属性表示元素的CSS水平宽度,其他都与Element.offsetHieght一致
这两个属性都是只读属性,只比Element.clientHeight和Element.clientWidth多了边框的高度或宽度.如果元素的CSS设为不可见,则返回0.
## Element.offsetLeft,Element.offsetTop
Element.offsetLeft返回当前元素左上角相对于Element.offsetParent节点的水平唯一,Element.offsetTop返回垂直唯一,单位为像素.通常,这两个值是指相对于父节点的唯一

# 第三十三课 CSS操作
## HTML元素的style属性
操作CSS样式最简单的方法,就是使用网页元素节点的setAttribut方法直接操作网页元素的style属性

## 元素节点的style属性
var divStyle = document.querySelector('div').style;

## ccsText属性
var divStyle = document.querySelector('div').style;
divStyle.cssText = 'background-color:red;'+'boreder:1px solid black'+'height:100px;'+'width:100px;';

# 第三十四课 事件处理程序
事件处理程序分为:
1.HTML事件处理
2.DOM0级事件处理
3.DOM2级事件处理

## HTML事件
    <div id="div">
        <button id="btn1" onclick="demo()">按钮</button>
    </div>
    <script>
        function demo(){
            alert("Hello! Html事件处理");
        }
    </script>

## DOM 0级事件处理
    <div id="div">
        <button id="btn1">按钮</button>
    </div>
    <script>
        var btn1=document.getElementById("btn1");
        btn1.onclick = function(){alert("Hellow DOM0级事件处理程序1");};//被覆盖
        btn1.onclick = function(){alert("Hellow DOM0级事件处理程序2");};
    </script>

## DOM2级事件处理
    <div id="div">
        <button id="btn1">按钮</button>
    </div>
    <script>
        var btn1 = document.getElementById("btn1");
        btn1.addEventListener("click", demo1);
        btn1.addEventListener("click", demo2);
        btn1.addEventListener("click", demo);
        function demo1() { alert("DOM2级事件处理程序1"); };
        function demo1() { alert("DOM2级事件处理程序2"); };
        function demo1() { alert("DOM2级事件处理程序3"); };

        btn1.removeEventListener("click",demo2);
    </script>
==不会被覆盖==

# 第三十五课 Event事件对象
事件发生后,会产生一个事件对象,作为参数传给监听函数.
## Event对象属性
1.Event.Target
2.Event.type
### Event.target
Event.target属性返回事件当前所在的节点
### Event.type
Event.tpye属性返回一个字符串，表示事件类型。事件的类型实在生成事件的时候。该属性只读
## Event对象方法
1.Event.preventDefault()
2.Event.stopPropagation()
### Event.preventDefault
Event.preventDefult方法取消浏览器对当前事件的默认行为。比如点击链接后，浏览器默认会跳转到另一个页面，使用这个方法以后，就不会跳转了

### Event.stopPropagation
stopPropagation方法阻止事件在DOM中继续传播，防止再触发定义在别的节点上的监听函数，但是不包括在当前节点上其他的事件监听函数

# 第三十六课 事件类型
## 鼠标事件
鼠标事件指与鼠标相关的事件,具体的事件主要有以下一些
1.click:按下鼠标时触发
2.dbclick:在同一个元素上双击鼠标时触发
3.mousedown:按下鼠标键时触发
4.moveup:释放按下的鼠标键时触发
5.mousemove:当鼠标在节点内部移动时触发,当鼠标持续移动时,该事件会连续触发.
6.mouseenter:鼠标进入一个节点时触发,进入子节点不会触发这个事件
7.mouseleave:鼠标离开一个节点时触发,离开父节点不会出发这个事件
8.mouseover:鼠标进入一个节点时触发,进入子节点会再一次触发这个事件
9.mouseout:鼠标离开一个节点时触发,离开父节点也会触发这个事件
10.wheel:滚动鼠标的滚轮时触发
==温馨提示:这些方法在使用时,除了DOM2级事件,都需要添加前缀on==

## 键盘事件
键盘事件由用户击打键盘触发，主要有keydown、keypress、keyup三个事件
1.keydown:按下键盘时触发。
2.keypress:按下有值的键时触发，即按下Ctrl、Alt、Shift、Meta这样无值的键，这个事件不会触发。对于有值的键，按下时先出发keydown事件，再触发这个事件
3.keyup:松开键盘时触发该事件

### event对象
keyCode:唯一标识

## 表单事件
表单事件是在使用表单元素及输入框元素可以监听的一系列事件
1.input事件
2.select事件
3.Change事件
4.reset事件
5.submit事件
### input事件
input事件当input、select、textarea的值发生变化时触发。对于复选框checkbox或单选框radio，用户改变选项时，也会触发这个事件
input事件的一个特点，就是会连续触发，比如用户每按下一次按键，就会触发一次input事件
### select事件
select事件当在input、textarea里面选中文本时触发
### Change事件
Change事件当input、select、textarea的值发生变化时触发。它与input事件的最大不同，就是不会连续出发，只有当全部修改完成时才会触发
### reset事件，submit事件
这两个事件发生在表单对象form上，而不是发生在表单的成员上。
reset事件当表单重置时触发。
submit事件当表单数据向服务器提交时触发。注意，submit事件的发生对象是form元素，而不是button元素，因为提交的是表单，而不是按钮

# 第三十八课 事件代理（事件委托）
由于事件会在冒泡阶段向上传播到父节点，即点击子元素可以触发父元素的相关事件，因此可以把子节点的监听函数定义在父节点上，由父节点的监听函数统一处理多个子元素的事件。这种方法叫做事件的代理（delegation）

# 第三十九课 定时器
## setTimeout()
JavaScript提供定时执行代码的功能，叫做定时器，主要有setTimeout()和setInterval()这两个函数来完成。它们向任务队列添加定时任务
setTimeout函数用来指定某个函数或某段代码，在多少毫秒之后执行。它返回一个整数，表示定时器的编号，以后可以用来取消这个定时器。
setTimeout函数接受两个参数，第一个参数func|code是将要推迟执行的函数名或者一段代码，第二个参数是delay是推迟执行的毫秒数
==还有一个需要注意的地方，如果回调函数是对象的方法，那么setTimeout使得方法内部的this关键字指向全局环境，而不是定义时所在的那个对象==
定时器可以进行取消

## setInterval
setInterval函数的用法与setTimeout完全一致，区别仅仅在于setInterval指定某个任务每隔一段时间就执行一次，也是无限次的定时执行

# 第四十课 防抖
防抖严格算起来应该属于性能优化的知识，但实际上遇到的频率相当高，处理不当或者放任不管就容易引起浏览器卡死。
从滚动条监听的例子说起：
在运行的时候会发现存在一个问题：这个函数的默认执行频率太高了。然而实际上我们并不需要如此高频的反馈，毕竟浏览器的性能是有限的，不应该浪费在这里，所以接着讨论如何优化这种场景
基于上述场景，首先提出第一种思路：在第一次触发事件时，不立即执行函数，而是给出一个期限值比如200ms，然后
1.如果在200ms内没有再次触发滚动事件，那么就执行函数
2.如果在200ms内再次触发滚动事件，那么当前的计时取消，重新开始计时
效果：如果短时间内大量触发同一事件，只会执行一次函数
实现：既然前面提到了计时，那实现的关键就在于setTimeout这个函数，由于还需要一个变量来保存计时，考虑维护全局纯净，可以借助闭包来实现
        function debounce(fn,delay){
            var timer = null;
            return function(){
                if(timer){
                    clearTimeout(timer);
                }
                timer = setTimeout(fn,delay);
            }
        }

        //滚动事件
        window.onscroll = debounce(scrollHandle,300);

        function scrollHandle(){
            var scrollTop = document.documentElement.scrollTop;
            console.log(scrollTop);
        }

### 防抖定义
对于短时间内连续触发的事件，防抖的含义就是让某个事件期限内，事件处理函数只执行一次

# 第四十一课 节流
节流严格算起来应该属于性能优化的知识，但实际上遇到的频率相当高，处理不当或者放任不管就容易引起浏览器卡死
如果在限定时间段内，不断触发滚动事件，只要不停止触发，理论上就永远不会输出当前距离顶部的距离
但是如果产品同学的期望处理方案时：即使用户不断拖动滚动条，也能在某个时间间隔之后给出反馈呢？
其实很简单：我们可以设计一种类似控制阀门一样定期开放的函数，也就是让函数执行一次后，在某个时间段内暂时失效，过了这段时间后再重新激活
效果：如果短时间内大量触发同一事件，那么函数执行一次之后，该函数在指定的时间期限内不再工作，直至过了这段时间才重新生效

## 实现
function throttle(fn,delay){
            var valid = true;
            return function(){
                if(!valid){
                    return false;
                }
                valid = false;
                setTimeout(function(){
                    fn();
                    valid = true;
                },delay);
            }
        }


        //滚动事件
        window.onscroll = throttle(scrollHandle,2000);

        function scrollHandle(){
            var scrollTop = document.documentElement.scrollTop;
            console.log(scrollTop);
        }
如果一直拖着滚动条进行滚动，那么会以300ms的时间间隔，持续输出当前位置和顶部的距离。讲完了这两个技巧，下面介绍以下平时开发中常遇到的场景：
1.搜索框input事件，例如要支持输入实时搜索可以使用节流方案，或者实现输入间隔大于某个值，就当做用户输入完成，然后开始搜索，具体使用哪种方案要看业务需要
2.页面resize事件，常见于需要做页面适配的时候。需要根据最终呈现的页面情况进行dom渲染
