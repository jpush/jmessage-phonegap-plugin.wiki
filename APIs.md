## Contents

- [初始化](#初始化)
  - [init](#init)
  - [setDebugMode](#setdebugmode)
- [注册、登录及用户属性维护]()
  - [register](#register)
  - [login](#login)

所有 API 基本为 `do(params, successCallback, errorCallback)` 的形式（有些方法不需要回调函数），其中 `params` 为 object， `successCallback` 和 `errorCallback` 为 function，会通过参数返回调用结果。

`errorCallback` 形式如下：

```js
function (error) {
  var code = error.code         // 错误码
  var desc = error.description  // 错误详细描述
}
```

错误码定义可参考：

- [JMessage Android Error Code](https://docs.jiguang.cn/jmessage/client/im_errorcode_android/)
- [JMessage iOS Error Code](https://docs.jiguang.cn/jmessage/client/im_errorcode_ios/)

## 初始化

### init

初始化插件。建议在应用起始页的构造函数中调用。

#### 示例

```js
JMessage.init({ isOpenMessageRoaming: true })
```

#### 参数说明

- isOpenMessageRoaming: 是否开启消息漫游功能。打开消息漫游之后，用户多个设备之间登录时，会自动将当前登录用户的历史消息同步到本地，同步完成后会触发 `syncRoamingMessage` 事件。

### setDebugMode

设置是否开启 debug 模式，开启后 SDK 将会输出更多日志信息，推荐在应用对外发布时关闭。

#### 示例

```js
JMessage.setDebugMode({ enable: true })
```

## 用户登录、注册及属性维护

### register

用户注册。

#### 示例

```js
JMessage.register({ username: 'username', password: 'password'},
  () => {
    // do something.

  }, (error) => {
    var code = error.code
    var desc = error.description
  })
```

#### 参数说明

- username: 用户名。在应用中用于唯一标识用户，必须唯一。支持以字母或者数字开头，支持字母、数字、下划线、英文点（.）、减号、@。长度限制：Byte(4~128)。
- password: 用户密码。不限制字符。长度限制：Byte(4~128)。

### login

用户登录。

#### 示例

```js
JMessage.login({ username: 'username', password: 'password' },
  () => {

  }, (error) => {
    var code = error.code
    var desc = error.description
  })
```

#### 参数说明

- username: 用户名。
- password: 用户密码。

### logout

用户登出。

#### 示例

```js
JMessage.logout()
```

### getMyInfo

获取当前登录用户信息。如果未登录会返回空对象。

关于 UserInfo 的构成，可以查看[文档](https://github.com/jpush/jmessage-phonegap-plugin/wiki/Models#userinfo)。

#### 示例

```js
JMessage.getMyInfo((myInfo) => {
  // do something.
})
```

### getUserInfo

获取用户信息。该接口可以获取不同 AppKey 下（即不同应用）的用户信息，如果 AppKey 为空，则默认为当前应用下。

#### 示例

```js
JMessage.getUserInfo({ username: 'username', appKey: 'your_app_key' },
  (userInfo) => {
    // do something.

  }, (error) => {
    var code = error.code
    var desc = error.description
  })
```

### updateMyPassword

更新当前登录用户的密码。

#### 示例

```js
JMessage.updateMyPassword({ oldPwd: 'old_password', newPwd: 'new_password' },
  () => {
    // do something.

  }, (error) => {
    var code = error.code
    var desc = error.description
  })
```

### updateMyAvatar

更新当前登录用户的头像。

#### 示例

```js
JMessage.updateMyAvatar({ imgPath: 'img_local_path' },
  () => {
    // do something.

  }, (error) => {
    var code = error.code
    var desc = error.description
  })
```

#### 参数说明

- imgPath: 本地图片文件的绝对路径地址。注意在 Android 6.0 及以上版本系统中，需要动态请求 `WRITE_EXTERNAL_STORAGE` 权限。
两个系统中的图片路径分别类似于：

  - Android：`/storage/emulated/0/DCIM/Camera/IMG_20160526_130223.jpg`
  - iOS：`/var/mobile/Containers/Data/Application/7DC5CDFF-6581-4AD3-B165-B604EBAB1250/tmp/photo.jpg`

### updateMyInfo

更新当前登录用户信息。包括了：昵称（nickname）、生日（birthday）、个性签名（signature）、性别（gender）、地区（region）和具体地址（address）。

#### 示例

```js
JMessage.updateMyInfo({ nickname: 'nickname' },
  () => {
    // do something.

  }, (error) => {
    var code = error.code
    var desc = error.description
  })
```

#### 参数说明

- nickname: 昵称。不支持字符 "\n" 和 "\r"；长度限制：Byte (0~64)。
- birthday: 生日日期的毫秒数。
- gender: 必须为 'male', 'female' 和 'unknown' 中的一种。
- 其余都为 `string` 类型，支持全部字符串；长度限制为 Byte (0~250)。

## 聊天

### sendTextMessage

发送文本消息。

#### 示例

```js
JMessage.sendTextMessage({ type: 'single', username: 'username', appKey: 'target_app_key',
  text: 'hello world', extras: {key1: 'value1'}, messageSendingOptions: JMessage.messageSendingOptions },
  (msg) => {
    // do something.

  }, (error) => {
    var code = error.code
    var desc = error.description
  })

// or

JMessage.sendTextMessage({ type: 'group', groupId: 'target_group_id', text: 'hello world',
  extras: {key1: 'value1'}, messageSendingOptions: JMessage.messageSendingOptions },
  (msg) => {
    // do something.

  }, (error) => {
    var code = error.code
    var desc = error.description
  })
```

#### 参数说明

- type: 会话类型。可以为 'single' 或 'group'。
- username: 对方用户的用户名。当 `type` 为 'single' 时，`username` 为必填。
- appKey: 对方用户所属应用的 AppKey。如果不填，默认为当前应用。
- groupId: 对象群组 id。当 `type` 为 'group' 时，`groupId` 为必填。
- text: 消息内容。
- extras: 自定义键值对。
- messageSendingOptions: 消息发送配置参数（只对 Android 生效）。支持的属性：
  - isShowNotification: 接收方是否针对此次消息发送展示通知栏通知。默认为 `true`。
  - isRetainOffline: 是否让后台在对方不在线时保存这条离线消息，等到对方上线后再推送给对方。默认为 `true`。
  - isCustomNotificationEnabled: 是否开启自定义接收方通知栏功能，设置为 `true` 后可设置下面的 `notificationTitle` 和 `notificationText`。默认未设置。
  - notificationTitle: 设置此条消息在接收方通知栏所展示通知的标题。
  - notificationText: 设置此条消息在接收方通知栏所展示通知的内容。

### sendImageMessage

发送图片消息。

#### 示例

```js
JMessage.sendImageMessage({ type: 'single', username: 'username', appKey: 'target_app_key',
  path: 'image_path', extras: {key1: 'value1'}, messageSendingOptions: JMessage.messageSendingOptions },
  (msg) => {
    // do something.

  }, (error) => {
    var code = error.code
    var desc = error.description
  })

// or

JMessage.sendTextMessage({ type: 'group', groupId: 'target_group_id', path: 'image_path',
  extras: {key1: 'value1'}, messageSendingOptions: JMessage.messageSendingOptions },
  (msg) => {
    // do something.

  }, (error) => {
    var code = error.code
    var desc = error.description
  })
```

#### 参数说明

- type: 会话类型。可以为 'single' 或 'group'。
- username: 对方用户的用户名。当 `type` 为 'single' 时，`username` 为必填。
- appKey: 对方用户所属应用的 AppKey。如果不填，默认为当前应用。
- groupId: 对象群组 id。当 `type` 为 'group' 时，`groupId` 为必填。
- path: 本地图片的绝对路径。格式分别类似为：
  - Android：`/storage/emulated/0/DCIM/Camera/IMG_20160526_130223.jpg`
  - iOS：`/var/mobile/Containers/Data/Application/7DC5CDFF-6581-4AD3-B165-B604EBAB1250/tmp/photo.jpg`
- extras: 自定义键值对。
- messageSendingOptions: 消息发送配置参数（只对 Android 生效）。支持的属性：
  - isShowNotification: 接收方是否针对此次消息发送展示通知栏通知。默认为 `true`。
  - isRetainOffline: 是否让后台在对方不在线时保存这条离线消息，等到对方上线后再推送给对方。默认为 `true`。
  - isCustomNotificationEnabled: 是否开启自定义接收方通知栏功能，设置为 `true` 后可设置下面的 `notificationTitle` 和 `notificationText`。默认未设置。
  - notificationTitle: 设置此条消息在接收方通知栏所展示通知的标题。
  - notificationText: 设置此条消息在接收方通知栏所展示通知的内容。

### sendVoiceMessage

发送语音消息。

#### 示例

```js
JMessage.sendVoiceMessage({ type: 'single', username: 'username', appKey: 'target_app_key',
  path: 'voice_file_path', extras: {key1: 'value1'}, messageSendingOptions: JMessage.messageSendingOptions },
  (msg) => {
    // do something.

  }, (error) => {
    var code = error.code
    var desc = error.description
  })

// or

JMessage.sendTextMessage({ type: 'group', groupId: 'target_group_id', path: 'voice_file_path',
  extras: {key1: 'value1'}, messageSendingOptions: JMessage.messageSendingOptions },
  (msg) => {
    // do something.

  }, (error) => {
    var code = error.code
    var desc = error.description
  })
```

#### 参数说明

- type: 会话类型。可以为 'single' 或 'group'。
- username: 对方用户的用户名。当 `type` 为 'single' 时，`username` 为必填。
- appKey: 对方用户所属应用的 AppKey。如果不填，默认为当前应用。
- groupId: 对象群组 id。当 `type` 为 'group' 时，`groupId` 为必填。
- path: 本地音频文件的绝对路径。
- extras: 自定义键值对。
- messageSendingOptions: 消息发送配置参数（只对 Android 生效）。支持的属性：
  - isShowNotification: 接收方是否针对此次消息发送展示通知栏通知。默认为 `true`。
  - isRetainOffline: 是否让后台在对方不在线时保存这条离线消息，等到对方上线后再推送给对方。默认为 `true`。
  - isCustomNotificationEnabled: 是否开启自定义接收方通知栏功能，设置为 `true` 后可设置下面的 `notificationTitle` 和 `notificationText`。默认未设置。
  - notificationTitle: 设置此条消息在接收方通知栏所展示通知的标题。
  - notificationText: 设置此条消息在接收方通知栏所展示通知的内容。