```
+-- config
+-- src
|   +-- contents
|   |   +-- pdf.js
|   |   +-- select.js
|   +-- display
|   +-- options
|   +-- popup
|   +-- init.js
|   +-- translate.js
+-- static
|   +-- _locales
|   +-- icon
|   +-- pdf
```
##### contents
其中包含插件的两个content scripts
+ pdf.js 用于在浏览器读取.pdf文件时，自动跳转到自带的pdf阅读器[pdf.js](https://github.com/mozilla/pdf.js)
+ select.js 用于实现划词翻译的功能

##### display
负责在当前窗口中生成侧边栏，展示翻译结果
在这一模块中，使用了自己编写的简易模板渲染引擎，负责将翻译结果的结构化的数据和静态页面进行渲染，生成用于展示的html内容

##### options
负责设置界面

##### popup
负责弹出界面
包括'翻译输入框'，源语言和目标语言的选项

+ engine.js
 简易渲染引擎(render函数)
+ tempalte.js
 存放模板内容
+ display.js
 将获得的翻译结果对象使用render()函数渲染出侧边栏中的页面
 负责生成侧边栏，弹出侧边栏，收回侧边栏



##### translate.js
负责主要的翻译功能
+ 发送翻译请求
+ 处理返回的数据，将其转换为规整的数据结构
+ 将翻译结果对象传给display模块，由display模块展示翻译结果

##### select.js
负责划词翻译功能

##### init.js
负责在插件刚安装时，初始化所有设置项的默认设定

##### _locales
负责插件的国际化，使插件支持多种语言
目前支持中文简体，中文繁体，英语