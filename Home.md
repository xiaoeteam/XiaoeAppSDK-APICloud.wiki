

## 1. 前置条件

1、注册使用小鹅店铺，取得店铺 app_id
2、购买小鹅店铺sdk接入服务，取得 client_id

SDK相关参数名词解释

| 参数名  | 描述  |备注   |
| ------------ | ------------ | ------------ |
| app_id  | 店铺id  |  小鹅店铺的店铺id，在管理台获取 |
| client_id  | 客户端id（对应Client ID）  |  开通sdk服务后在管理台获取 |
| secret_key  |  店铺配置安全密钥 |  开通sdk服务后在管理台获取 |
| resource_type  | 课程类型 1:图文 2:音频 3:视频 4:直播  5:会员 6:专栏   | 根据实际资源类型设置  |
| resource_id  | 课程资源id  | 在管理台获取  |

SDK-URL链接配置规则说明

| 参数名  | 规则说明  |备注   |
| ------------ | ------------ | ------------ |
| 店铺首页  |  https://{{app_id}}.sdk.xiaoe-tech.com/#/home  |  动态参数 app_id：小鹅店铺id  |
| 单个课程详情页  | https://{{app_id}}.sdk.xiaoe-tech.com/#/detail/{{resource_type}}/{{resource_id}}  |  动态参数 app_id：小鹅店铺id， resource_type：资源类型， resource_id：该资源的ID |




## 2. 接入

SDK 导入请查看 [Wiki](https://github.com/xiaoeteam/XiaoeAppSDK-APICloud/wiki "Wiki")

## 3. 使用

#### 1. 配置 config.xml 文件 

名称：xeShopSDK
必要参数：clientId、appId、scheme
可选参数：isLog

```xml
<feature name="xeShopSDK">
        <param name="clientId" value="xxx clientId xxx"/>
        <param name="appId" value="xxx appId xxx"/>
        <param name="scheme" value="xxx ios项目的urlScheme  xxx"/>
        <param name="isLog" value="true|false"/>
</feature>
<preference name="urlScheme" value=" xx ios项目的urlScheme  x " />
```
#### 2. 添加模块

1、模块包下载：

- iOS 模块包：[下载](https://github.com/xiaoeteam/XiaoeAppSDK-APICloud/tree/master/iOS/Release/xeShopSDK.zip)
- Android 模块包：[下载](https://github.com/xiaoeteam/XiaoeAppSDK-APICloud/tree/master/Android/Release/xeShopSDK.zip)

2、在 APICloud 开发控制台选择应用，在右侧菜单栏选择：端开发 -> 模块
3、选择自定义模块菜单来上传对应模块

- 模块名称务必与 Zip 压缩包名称相同
- 上传模块选择 iOS 和 Android 版模块压缩包上传，填写模块概要、版本设置等信息后点击保存

![](http://doc.xiaoeknow.com/server/../Public/Uploads/2020-03-19/5e72ee9b2fb5f.png)

- 上传成功后，务必点击上传后模块 “+” 号，才能将自定义模块添加至项目

![](http://doc.xiaoeknow.com/server/../Public/Uploads/2020-03-19/5e72eef4948de.png)

#### 3. 初始化 SDK

使用 SDK 前需要先初始化。

```javascript
// 引入xeShopSDK模块
var xeShopSDK = api.require('xeShopSDK');

apiready = function() {
	// 初始化SDK
	xeShopSDK.init();
}

```

#### 4. 界面展示（注意调用顺序）

自定义导航样式（可选）

```javascript
// 设置标题
xeShopSDK.setTitle({
	title: "店铺标题"
});

// 设置风格，图片位置需存放于images下ios/android对应目录
// 每一项都是可选项，不设置则使用默认值
xeShopSDK.setNavStyle({
    titleColor: "#333333" ,//标题颜色
    titleFontSize: 18, //标题字体大小
    backgroundColor: "#eeeeee", //标题栏背景
    backIconImageName: "image/back_icon.png", //返回按钮图片名称
    closeIconImageName: "image/close_icon.png", //关闭按钮图片名称
    shareIconImageName: "image/share_icon.png" //分享按钮图片名称
  }) ;

```

使用`xeShopSDK.open()`来展示店铺界面

```javascript
// 打开 SDK WebView
// url 加载链接, callBack 加载信息回调
// callback SDK通知回调，当SDK触发某个事件时会触发回调，APP侧可以做出相应处理。
xeShopSDK.open({ url: "店铺链接" }}, callback);
```

#### 5. 登录态同步

当遇到需要登陆才可以访问的页面时，会触发下面的回调，此时去获取登录态信息，并同步给 SDK。

```javascript
var param = {
  url: xeShopSDKParams.shopUrl
};
var xeShopEvents = {
  Login: 501,
  Share: 503,
};
var callback = function (ret, err) {
  if (ret) {
	var result = JSON.stringify(ret)
	console.log(result);
	switch (ret.code) {
	  case xeShopEvents.Login:
		// 收到登陆请求
        // 这里应该调用登陆接口，获取到 cookie_key, cookie_value,
        // 并通过 XESDK.synchronizeToken() 同步至 SDK
		break;
	  case xeShopEvents.Share:
		// 收到分享的回调数据
        // TODO: 在这里自定义分享操作
		break;
	}
  } else {
	console.log(JSON.stringify(err));
  }
};
xeShopSDK.open(param, callback);
```

#### 6. 同步认证信息

用户可以提前进行登录，登录后获取认证信息，并同步给小鹅通SDK 
方法如下：

```javascript
 xeShopSDK.synchronizeToken({
 	token_key: "登录接口返回的tokenKey",
	token_value: "登录接口返回的tokenValue"
});
```

#### 7. 清除认证信息

在三方 App 内发生用户切换或用户退出的时, 为了避免出现客户信息混乱, 请务必执行如下代码登出小鹅通用户角色.

代码示例:

```javascript
xeShopSDK.logoutSDK();
```
#### 8. 日志开关

SDK 提供了日志功能，默认日志为关闭状态. 开发者可以通过以下设置打开日志开关.

```javascript
// 是否开启控制台日志输出，默认为 false。
xeShopSDK.isLog({ isLog: true });
```