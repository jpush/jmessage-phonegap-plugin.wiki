# Versions

支持系统：
- Android 2.3 (API 9) 及以上；
- iOS 7 及以上。

需要 Cordova 版本 >= 3.0。

# Installation

在项目目录下执行：
```
$ cordova plugin add jmessage-phonegap-plugin --variable APP_KEY=your_app_key
```

或

```
$ cordova plugin add https://github.com/jpush/jmessage-phonegap-plugin.git --variable APP_KEY=your_app_key
```

或下载到本地执行：

```
$ cordova plugin add <plugin_local_path> --variable APP_KEY=your_app_key
```

> 注：APP_KEY 是在[极光](https://www.jiguang.cn/)官网注册并创建应用得到的，极光控制台使用指南可以看[这里](https://docs.jiguang.cn/jpush/console/Instructions/)。

如果项目所基于的 [cordova-android](https://github.com/apache/cordova-android) 版本低于 6.3.0，还需要安装 [cordova-plugin-compat](https://github.com/apache/cordova-plugin-compat) 插件以支持 Android 6.0 及以上在运行时请求权限。
