# 萝卜丝·IM开发文档

> 第一步：在项目build.gradle的 allprojects -> repositories 添加

```java
maven {
    url  "https://dl.bintray.com/jackning/maven"
}
```

> 修改完后，效果如下：

```java
allprojects {
    repositories {
        jcenter()
        google()
        maven {
            url  "https://dl.bintray.com/jackning/maven"
        }
    }
}
```

> 第二步：在module的build.gradle dependencies 里面添加依赖库，两种方法二选其一：

> 方法一：基于默认UI

```java
// 加载核心库
implementation 'com.bytedesk:core:1.7.7'
// 加载默认UI库
implementation 'com.bytedesk:ui:1.7.7'
```

> 方法二：自定义对话界面UI

```java
// 加载核心库
implementation 'com.bytedesk:core:1.7.7'
// 首先将工程中的bytedesk-ui module加入自己项目
implementation project(':bytedesk-ui')
```

## AndroidManifest.xml

> 添加权限

```java
<uses-permission android:name="android.permission.WAKE_LOCK" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
```

> 其他

```java
<!--萝卜丝bytedesk.com代码 开始-->

<!--对话页面-->
<activity
    android:name="com.bytedesk.ui.activity.ChatActivity"
    android:screenOrientation="portrait"/>

<activity
    android:name="com.bytedesk.ui.activity.ChatWxActivity"
    android:screenOrientation="portrait"/>

<!--群组会话详情页-->
<activity
    android:name="com.bytedesk.ui.activity.GroupProfileActivity"
    android:screenOrientation="portrait"/>

<!--二维码-->
<activity
    android:name="com.bytedesk.ui.activity.QRCodeActivity"
    android:screenOrientation="portrait"/>

<!--联系人列表-->
<activity
    android:name="com.bytedesk.ui.activity.ContactSelectActivity"
    android:screenOrientation="portrait"/>

<!--URL浏览器页面-->
<activity
    android:name="com.bytedesk.ui.activity.BrowserActivity"
    android:screenOrientation="portrait"/>

<!--查看图片-->
<activity
    android:name="com.bytedesk.ui.activity.BigImageViewActivity"
    android:screenOrientation="portrait"/>

<!--长连接service-->
<service android:name="com.bytedesk.paho.android.service.MqttService"/>
<!--下载录音-->
<service android:name="com.bytedesk.core.service.BDDownloadService"/>
<!--录音以及播放-->
<service android:name="com.bytedesk.ui.recorder.KFRecorderService"/>

<!-- 监听网络变化 -->
<receiver android:name="com.bytedesk.core.receiver.BDNetworkConnectivityReceiver" >
    <intent-filter>
        <action android:name="android.net.conn.CONNECTIVITY_CHANGE" />
    </intent-filter>
</receiver>

<receiver android:name="com.bytedesk.core.receiver.BDBootReceiver" >
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
        <category android:name="android.intent.category.HOME" />
    </intent-filter>
</receiver>

<receiver android:name="com.bytedesk.core.receiver.BDPowerReceiver" >
    <intent-filter>
        <action android:name="android.intent.action.ACTION_POWER_CONNECTED" />
        <action android:name="android.intent.action.ACTION_POWER_DISCONNECTED" />
    </intent-filter>
</receiver>

<!-- 监听屏幕解锁 -->
<receiver android:name="com.bytedesk.core.receiver.BDScreenReceiver">
    <intent-filter>
        <action android:name="android.intent.action.USER_PRESENT" />
    </intent-filter>
</receiver>

<!-- 完善兼容android N, 24相机访问权限-->
<!-- FIXME 注意：修改 android:authorities为 ${自己程序的包名applicationId}.provider -->
<provider
    android:name="android.support.v4.content.FileProvider"
    android:authorities="com.bytedesk.demo.provider"
    android:exported="false"
    android:grantUriPermissions="true">
    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/bytedesk_provider_paths"/>
</provider>
<!--./萝卜丝bytedesk.com代码 结束-->
```

## res/values/styles.xml

> 添加样式

```java
<style name="AppTheme" parent="QMUI.Compat.NoActionBar">
    <!-- 配置Android提供的theme -->
    <item name="android:textAppearanceListItemSmall">@style/QDTextAppearanceListItemSmall</item>
    <item name="android:textAppearanceListItem">@style/QDtextAppearanceListItem</item>
    <item name="android:listPreferredItemHeight">?attr/qmui_list_item_height_higher</item>
    <item name="android:listPreferredItemHeightSmall">?attr/qmui_list_item_height</item>

    <!-- 配置qmui提供的theme -->
    <item name="qmui_config_color_blue">@color/app_color_blue</item>
    <item name="qmui_round_btn_bg_color">@color/s_btn_blue_bg</item>
    <item name="qmui_round_btn_border_color">@color/s_btn_blue_border</item>
    <item name="qmui_round_btn_text_color">@color/s_btn_blue_text</item>
    <item name="qmui_content_spacing_horizontal">20dp</item>
    <item name="qmui_content_padding_horizontal">@dimen/qmui_content_spacing_horizontal</item>

    <item name="QMUITopBarStyle">@style/QDTopBar</item>

    <!-- 配置app自己的theme -->
    <item name="app_primary_color">@color/app_color_blue</item>
    <item name="app_content_bg_color">@color/qmui_config_color_white</item>
</style>
```

## 注册接口

## 登录接口

- 获取appkey：登录后台->所有设置->应用管理->APP->appkey列
- 获取subDomain，也即企业号：登录后台->所有设置->客服账号->企业号

> 登录接口，默认用户名登录，系统自动生成一串数字作为用户名，其中appkey和企业号需要替换为真实值

```c++
```

## 联系人接口

> 获取联系人列表接口

```c++
```

## 群组接口

> 获取群组列表接口

```c++
```

> 创建群组接口

```c++
```

> 进入群聊接口

```c++
```

## 会话接口

> 获取会话列表接口

```c++
```

> 进入会话接口

```c++
```

## 排队接口

> 获取排队列表接口

```c++
```

> 接入排队接口

```c++
```

## 设置接口

> 设置自动回复接口

```c++
```

> 设置接待状态接口

```c++
```

## 其他接口

> 退出登录接口

```c++
```
