## 简介：
YHFastBuildSDK是易惠科技有限公司iOS团队调试项目实时编译的一个工具，

主要是利用第三方InjectionIII软件来调试.

如果对其原理感觉兴趣的同学可以去官网查看。

[InjectionIII官方地址](https://github.com/johnno1962/InjectionIII)

## 本文主要介绍使用方法

### 1、如何引入该SDK
```
pod 'YHFastBuildSDK'
```

### 2、安装软件InjectionIII：

2.1、到app store下载InjectionIII软件安装到MAC 

或者 

2.2、下载YHFastBuildSDK的源代码，

里面app文件夹里有InjectionIII的压缩包，

解压放到Mac应用程序里。

### 3、如何调试：

**3.1、引入头文件**

 ```
 #import <YHFastBuildSDK/YHFastBuild.h>
 ```

**3.2、初始化**

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
 {

     // Override point for customization after application launch.

     [YHFastBuild buildJustInTime];

     return YES;
 }
 ```

**3.3、在需要修改的文件里添加以下方法，可以在项目运行后再添加**

```
 -(void)injected{

//TODO: *** do any thing you want
     NSLog(@"build succ");    
}

```

**3.4 在Mac打开InjectionIII，**

**在其对应的菜单中：Open Project,选择对应的项目路径。**

**3.5 运行项目，
如果InjectionIII与项目连接成功，在控制台会输出：💉 Injection connected 👍**

**3.6 代码调试完需要放到相应的位置，不能直接放在injected方法里；**
