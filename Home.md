# JSA4Cocoa
JSA4Cocoa是[JSAppSugar](https://github.com/JSAppSugar/JSAppSugar)的Cocoa实现，使用JSA4Cocoa提供的API，你可以在iOS/Mac开发中调用使用JSAppSugar语法糖函数定义的JavaScript对象，同时也可以让JavaScript程序使用原生类而无需对原有程序做任何修改。

## 创建JSA4Cocoa实例
使用默认配置创建JSA4Cocoa实例
```objective-c
JSA4Cocoa* jsa = [[JSA4Cocoa alloc]init];
[jsa startEngine];
```
一个JSA4Cocoa实例表示了一个JavaScript Context，不同的JavaScript Context中运行的JavaScript程序之间是隔离的。一般来说，一个应用应只使用一个JSA4Cocoa实例。
### 设置自定义JavaScript类文件加载器
JSA4Cocoa默认使用JSADefaultClassLoader类加载器加载对应的JavaScript类定义文件，该加载器使用[NSBundle mainBundle]从程序根路径开始加载资源文件。

出于对程序安全的考虑，你应该实现自己的JS类加载器程序，以便对JS程序进行加密处理。实现一个JS类加载器应实现JSAClassLoader协议，定义如下：
```objective-c
@protocol JSAClassLoader <NSObject>
-(NSString *) loadJSClassWithName:(NSString *) className;
@end
```
通过类名(不含.js)，加载到对应的JS类定义文件。并在[jsa startEngine]之前替换掉默认的JS类加载器：
```objective-c
[jsa setJSClassLoader: yourJSClassLoader];
```
[jsa startEngine]默认从JSA4Cocoa的Bundle中加载JSA4Cocoa运行所需的js类文件，你也可以将JSAppSugar.js,JSA4Cocoa.js加密后使用你自己的JS类加载器来加载：
```objective-c
[jsa startEngineWithLoader: yourJSClassLoader];
```

