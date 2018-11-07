# JSA4Cocoa
JSA4Cocoa是[JSAppSugar](https://github.com/JSAppSugar/JSAppSugar)的Cocoa实现，使用JSA4Cocoa提供的API，你可以在iOS/Mac开发中调用使用JSAppSugar语法糖函数定义的JavaScript对象，同时也可以让JavaScript程序使用原生类而无需对原有程序做任何修改。

## 创建JSA4Cocoa实例
使用默认配置创建JSA4Cocoa实例
```objective-c
JSA4Cocoa* jsa = [[JSA4Cocoa alloc]init];
[jsa startEngine];
```
一个JSA4Cocoa实例表示了一个JavaScript Context，不同的JavaScript Context中运行的JavaScript程序之间是隔离的。一般来说，一个应用应只使用一个JSA4Cocoa实例。
