
***
# 前端开发总结 （待补充）

## 目录

* [基础规范](#HTML5)
  + [HTML5](#HTML5)
  + [CSS](#CSS)
  + [Javascript](#Javascript)
  + [团队编码风格](#团队编码风格)
* [前端性能优化](#前端性能优化)
  + [静态资源](#静态资源)
  + [浏览器渲染](#浏览器渲染)
  + [缓存机制](#缓存机制)
  + [react & webpack](#缓存机制)
* [Web安全](#Web安全)
  + [XSS](#XSS)
  + [CSRF](#CSRF)
  + [数据通道安全](#数据通道安全)
  + [浏览器安全](#浏览器安全)
* [其他](#其他)


## 基础规范
### HTML5

#### Doctype

第一行统一使用HTML5标准：<!DOCTYPE html>
```
<!DOCTYPE html>
```
#### 字符编码

标记必须通过UTF-8编码
```
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
```

#### Meta 的使用
```
<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
<meta http-equiv="Cache-Control" content="max-age=7200" />
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
根据具体需求按需选择,可参看：[cool-head](https://github.com/hzlzh/cool-head)


### CSS

* 使用两个空格的 soft tabs — 这是保证代码在各种环境下显示一致的唯一方式。
* 使用组合选择器时，保持每个独立的选择器占用一行。
* 为了代码的易读性，在每个声明的左括号前增加一个空格。
* 声明块的右括号应该另起一行。
* 每条声明 : 后应该插入一个空格。
* 每条声明应该只占用一行来保证错误报告更加准确。
* 所有声明应该以分号结尾。虽然最后一条声明后的分号是可选的，但是如果没有他，你的代码会更容易出错。
* 逗号分隔的取值，都应该在逗号之后增加一个空格。
* 不要在颜色值 `rgb()`, `rgba()`, `hsl()`, `hsla()`, 和 `rect()` 中增加空格
* 不要在属性取值或者颜色参数前面添加不必要的 0 (比如，使用 `.5` 替代 `0.5` 和 `-.5px` 替代 `0.5px`)。
* 所有的十六进制值都应该使用小写字母，例如 `#fff`。因为小写字母有更多样的外形，在浏览文档时，他们能够更轻松的被区分开来。
* 尽可能使用短的十六进制数值，例如使用 `#fff` 替代 `#ffffff`。
* 为选择器中得属性取值添加引号，例如 `input[type="text"]`。 他们只在某些情况下可有可无，所以都使用引号可以增加一致性。
* 不要为 0 指明单位，比如使用 `margin: 0`; 而不是 `margin: 0px`;。

详见：[**css guide**](http://zoomzhao.github.io/code-guide/#css-syntax)

参考：
+ [css guide lines](http://cssguidelin.es/)
+ [通用 CSS 笔记、建议与指导](https://github.com/chadluo/CSS-Guidelines/blob/master/README.md)

### Javascript

#### 详见 [Javascript 编码规范](https://github.com/kdi-vat/summarys/wiki/Javascript-%E7%BC%96%E7%A0%81%E8%A7%84%E8%8C%83)

### 团队编码风格

项目编码前需统一团队格式化工具及规则，用工具统一风格。相关配置文件应集成进项目，而不是配置在ide中。
建议采用 `ESLint + Prettier` 或 `TSLint + Prettier` 统一风格。

待补充...


## 前端性能优化

### 静态资源

#### 资源压缩
+ 压缩 css 和 js 文件
+ 开启 gzip 压缩

#### 图片资源优化
+ 压缩图片
+ CSS效果和动画: 用 CSS 实现的效果代替图片，可以得到类似 SVG 的效果，即与缩放和像素无关，且可以进行压缩，以减少字节数
+ 网页字体: 针对色彩单一的图像可以用 `iconfont` 代替，不适合色彩复杂的图像
+ canvas: 高性能的动画支持，适合画光栅类图像
+ base64编码: 图片小于2KB的情况下采用
+ 渐进式图片加载或懒加载等方式

### 浏览器渲染

#### 加载过程优化
+ 不要在HTML中写内联脚本 <script> 块
+ CSS 必须放在文档的 `<head>` 部分, Javascript 放在 `</body>` 标签的前面
+ 预加载策略

#### 减少重绘重排

+ debounce & throttle
+ 批量操作
+ 缓存元素进行处理
+ 复杂动画脱离文档流

#### 优化Javascript执行
优先级如下：
1. 改变页面视觉习性的脚本绝对要首先执行
2. 页面内容初始化
3. 页面标题、顶部导航和页脚的初始化
4. 事件绑定
5. 网页流量分析，以及其他第三方脚本等

### 缓存机制

设置缓存策略，相关header字段：Cache-Control, Expires, Last-Modified, ETag

静态资源添加版本号或hash值

### react & webpack
* 拆分基础框架库并缓存
* 使用 `SplitChunksPlugin` 自动拆分业务基础库
* Code Splitting
* 使用 Key
* `React.Lazy()` & `Suspense`
* `React.PureComponent` & `React.Memo`
* `shouldComponentUpdate` 优化
* `useMemo` & `useCallback`


## Web安全

### XSS
防御措施
* 过滤特殊字符、编码、转义
* 页面输入限制长度特殊字符等
* 使用 HTTP 头指定类型(Content Security Policy)
在服务端使用 HTTP的 `Content-Security-Policy` 头部来指定策略，或者在前端设置 meta 标签

```
Content-Security-Policy: default-src 'self'
```

```
<meta http-equiv="Content-Security-Policy" content="form-action 'self';">
```

### CSRF
防御措施
* 验证码
* 检查referer字段
* 使用Token
* 对 Cookie 设置 `SameSite` 属性

### 数据通道安全
https

### 浏览器安全
* 代码层面的压缩混淆
* 划分权限显示与否不要使用 `display`, `visible`, `opacity` 
* `localStorage` 和 `sessionStorage` 禁止存储系统敏感信息（或加密存储）

## 其他

项目开始需要考虑的问题：
* 技术选型
* 需使用的第三方库开源协议
* 浏览器兼容性
* 自适应 or 响应式















