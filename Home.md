## 产品介绍

超级播放器是基于 `TXVodPlayer` 和 `TXLivePlayer` 实现的集视频信息拉取、横竖屏切换、清晰度选择、弹幕、直播时移、视频帧缩略图预览、视频帧文字描述等功能于一体的解决方案。

相关代码**完全开源**，帮助您在短时间内，打造一个媲美市面上各种流行视频App的播放体验。



![](https://mc.qcloudimg.com/static/img/c5a7b6e6e8cba617b76fee49aa03da18/image.png)



## 产品亮点

- 功能强大：视频信息自动拉取、横竖屏切换、弹幕展示、**悬浮窗播放**、**清晰度无缝切换**、**直播时移**、**视频帧缩略图预览**、**视频帧文字描述**。
- 集成简单：Android 使用 Module 方式集成，**一键完成** SDK 、相关 UI 资源引入，帮助您在短时间内即可完成集成。
- 完全开源：相关 UI 代码，**完全开源**。您可以按照需求，修改相关代码，实现个性化的 UI 界面。



## 产品接入

云产品接入总是面临配置失败、集成错误等问题，超级播放器 UI 资源通过 Android Module 集成，大大降低接入成本，**一键式、傻瓜式**接入。根据接入流程指引，**十分钟**即可跑通 Demo，**半小时**即可完成项目集成。



## 接入详情

### 接入准备

- 1.下载 SDK + Demo 开发包，下载地址为([Android](https://cloud.tencent.com/document/product/454/7873#Android))。
- 2.解压出下载好的开发包，我们可以看到如下文件：

![Android 解压开发包截图](https://main.qcloudimg.com/raw/53f705235825d1d14a0e074ebdfc8de6.png)

- 3.为了减少您的开发工作量，我们将播放器的 UI 代码完全开源，开源的代码位于 `lib_tcsuperplayer` Module 中。



注意：

- 为了减少开发的工作量以及后续的更新升级，不建议您修改 `lib_tcsuperplayer` 包名以及相关类名。



### 接入流程

#### 1. 新建工程

新建一个工程，取名为 SuperPlayerTest，工程如下图所示：

![Android SuperPlayerTest工程示意图](https://main.qcloudimg.com/raw/f86161561ff45db7cc09bf2cf5ffafe0.png)



#### 2.修改工程gradle

修改工程的 `build.gralde` ，内容如下：

\```java

...

allprojects {

​    repositories {

​        ...



​        flatDir {

​            dirs 'libs'

​            dirs project(':app').file('libs')

​        }

​    }

}

...

\```

如图所示：

![Android 工程gradle修改示意图](https://main.qcloudimg.com/raw/412f56ab1b8849f67c34c363fc9aef1c.png)



注意：

- 增加该代码段是为了工程中所有的 Module 都可以查到我们后续导入的 aar 文件，避免编译错误。



#### 3.导入aar

将开发包中提供的 aar 文件，导入到 `app/libs/LiteAVSDK_XXX.aar` (本例使用的是 LiteAVSDK_Professional_4.9.206.aar)，并且在您的项目中指明使用该库：

\```java

android {

​    defaultConfig {

​        ...

​        ndk {

​            abiFilters "armeabi", "armeabi-v7a"

​        }

​    }

​    ...

​    sourceSets {

​        main {

​            jniLibs.srcDirs = ['libs']

​        }

​    }

}



dependencies {

​    ...

​    //LiteAVSDK_XXX请按照下载的对应版本填写具体版本号，否则会出现编译错误。(本例使用的是 LiteAVSDK_Professional_4.9.206)

​    compile(name: 'LiteAVSDK_Professional_4.9.206', ext: 'aar')

​    ...

}

\```

如图所示：

![Android app gradle修改示意图](https://main.qcloudimg.com/raw/781b5f70a9a08e13c5db355ec4614588.png)



注意：

- `compile(name: 'LiteAVSDK_Professional_4.9.206', ext: 'aar')` 请勿写成 `compile(name: 'LiteAVSDK_Professional_4.9.206.aar', ext: 'aar')` ，无需加上后缀名。



#### 4. 导入 UI 资源 Module

为了减少您开发的工作量，推荐您导入开发包提供的 `lib_tcsuperplayer` Module 到工程中去，复用 UI 部分的代码。

Android Studio操作流程： File -> New -> Import Module，如图所示：

![Android 导入Module示意图1](https://main.qcloudimg.com/raw/aa38e1f1c7ced95fb80136e718dc83cc.png)

![Android 导入Module示意图2](https://main.qcloudimg.com/raw/cfc55c26c7dc63fa50175efe620a0bae.png)



当前工程结构如图所示：



![Android 导入lib后工程结构示意图](https://main.qcloudimg.com/raw/021e902c047d5678e4d26f78ddb29bcd.png)



#### 5.添加 module 依赖

修改 `app` 中的  `build.gradle`  添加对 `lib_tcsuperplayer` module 的依赖。

\```java

...

dependencies {

​    ...

​    compile project(':lib_tcsuperplayer')

}

...

\```

如图所示：

![Android app gralde增加依赖](https://main.qcloudimg.com/raw/bec640109f60679c6b7561de7f90691d.png)



#### 6. 修改 Module 的依赖

修改 `lib_tcsuperplayer` module 中的 `build.gralde` 添加****步骤2****中的 aar 依赖。

原来的依赖：

\```java

dependencies {

​    compile fileTree(dir: 'libs', include: ['*.jar'])

​    // LiteAVSDK

​    compile(name: 'LiteAVSDK_Professional', ext: 'aar')

​    // 超级播放器弹幕组件依赖

​    compile 'com.github.ctiao:DanmakuFlameMaster:0.5.3'

}

\```

修改后的依赖：

\```java

...

dependencies {

​    compile fileTree(dir: 'libs', include: ['*.jar'])

​    // LiteAVSDK

​    compile(name: 'LiteAVSDK_Professional_4.9.206', ext: 'aar')

​    // 超级播放器弹幕组件依赖

​    compile 'com.github.ctiao:DanmakuFlameMaster:0.5.3'

}

...

\```

如图所示：

![Android lib_tcsuperplayer gralde增加依赖](https://main.qcloudimg.com/raw/0f1e2494c58958af73ff9ea3aed5f52d.png)



注意：

- `lib_tcsuperplayer` 所依赖的 aar 版本必须与****步骤2****中的 aar 版本一致，否则会出现错误。

- 若您的项目也使用了 `com.github.ctiao:DanmakuFlameMaster:0.5.3` 该依赖库，在保证兼容的前提下，建议将库的版本号统一。



#### 7.添加权限

在您的项目 `app/AndroidManifest.xml` 中添加所需要的权限，如下所示



\```java

<!--网络权限-->

<uses-permission android:name="android.permission.INTERNET" />

<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />

<!--点播播放器悬浮窗权限-->

<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />

<!--存储-->

<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />

<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />

\```



注意： 

- 若 `targetSdkVersion` 在 `API 23 (Android 6.0)` 以上, 注意动态权限的申请；在 Demo 测试期间，您可以将 `targetSdkVersion` 设置为 `23` 进行测试。



#### 8.Rebuild Project

`rebuild` 一下 `project` 若没有发生错误，则工程配置成功。



#### 9.修改布局文件

在 `activity_main` 中，引入 `SuperPlayerView` 布局并设置相关属性，完整布局如下：

\```java

<?xml version="1.0" encoding="utf-8"?>

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"

​    xmlns:app="http://schemas.android.com/apk/res-auto"

​    xmlns:tools="http://schemas.android.com/tools"

​    android:layout_width="match_parent"

​    android:layout_height="match_parent"

​    tools:context="com.hans.superplayertest.MainActivity">



​    <com.tencent.liteav.demo.play.SuperPlayerView

​        android:id="@+id/main_super_player_view"

​        android:layout_width="match_parent"

​        android:layout_height="200dp" />



</LinearLayout>

\```

#### 10.修改 Activity

在 `MainActivity`中，绑定 `SuperPlayerView`，以点播视频为例，并初始化相关配置：

\```java

public class MainActivity extends AppCompatActivity {



​    private SuperPlayerView mSuperPlayerView;



​    @Override

​    protected void onCreate(Bundle savedInstanceState) {

​        super.onCreate(savedInstanceState);

​        setContentView(R.layout.activity_main);

​        mSuperPlayerView = findViewById(R.id.main_super_player_view);





​        // 播放器配置

​        SuperPlayerGlobalConfig prefs = SuperPlayerGlobalConfig.getInstance();

​        // 开启悬浮窗播放

​        prefs.enableFloatWindow = true;

​        // 设置悬浮窗的初始位置和宽高

​        SuperPlayerGlobalConfig.TXRect rect = new SuperPlayerGlobalConfig.TXRect();

​        rect.x = 0;

​        rect.y = 0;

​        rect.width = 810;

​        rect.height = 540;

​        prefs.floatViewRect = rect;

​        // 播放器默认缓存个数

​        prefs.maxCacheItem = 5;

​        // 设置播放器渲染模式

​        prefs.enableHWAcceleration = true;

​        prefs.renderMode = TXLiveConstants.RENDER_MODE_ADJUST_RESOLUTION;



​        //通过fileid方式的视频信息配置

​        SuperPlayerModel model = new SuperPlayerModel();

​        model.appid = 1252463788;  // 默认的app id

​        model.fileid = "5285890781763144364"; // 视频的fileid；

​        // 开始播放

​        mSuperPlayerView.playWithMode(model);



//        // 通过URL方式的视频信息配置

//        SuperPlayerModel model2 = new SuperPlayerModel();

//        model2.title  = "测试视频-720P";

//        model2.videoURL = "http://1252463788.vod2.myqcloud.com/95576ef5vodtransgzp1252463788/68e3febf4564972819220421305/v.f30.mp4";

//        // 开始播放

//        mSuperPlayerView.playWithMode(model2);



​    }





​    @Override

​    protected void onResume() {

​        super.onResume();

​        // 重新开始播放

​        if (mSuperPlayerView.getPlayState() == SuperPlayerConst.PLAYSTATE_PLAY) {

​            mSuperPlayerView.onResume();

​            if (mSuperPlayerView.getPlayMode() == SuperPlayerConst.PLAYMODE_FLOAT) {

​                mSuperPlayerView.requestPlayMode(SuperPlayerConst.PLAYMODE_WINDOW);

​            }

​        }

​    }



​    @Override

​    protected void onPause() {

​        super.onPause();

​        // 停止播放

​        if (mSuperPlayerView.getPlayMode() != SuperPlayerConst.PLAYMODE_FLOAT) {

​            mSuperPlayerView.onPause();

​        }

​    }



​    @Override

​    protected void onDestroy() {

​        super.onDestroy();

​        // 释放

​        mSuperPlayerView.release();

​        if (mSuperPlayerView.getPlayMode() != SuperPlayerConst.PLAYMODE_FLOAT) {

​            mSuperPlayerView.resetPlayer();

​        }

​    }

}

\```

#### 11.修改 AndroidManifest

在 `AndroidManifest` 中，对 `MainActivity` 增加一些配置：

\```java

<activity android:name=".MainActivity"

​    ....

​    android:screenOrientation="portrait"

​    android:configChanges="orientation|keyboardHidden|screenSize"

​    android:launchMode="singleTask"

​    android:windowSoftInputMode="stateHidden">

​    <intent-filter>

​        ....

​        <action android:name="android.intent.action.MAIN" />



​        <category android:name="android.intent.category.DEFAULT" />



​        <action android:name="com.tencent.liteav.demo.play.action.float.click" />

​    </intent-filter>

</activity>

\```

注意：

- `intent-filter` 中的 `action` 以及 `category` 是为了响应****悬浮窗模式下****重新切换到 Activity 界面的。

- `launchMode="singleTask"` 必须指定为 `singleTask` 否则悬浮窗模式切回 Activity 界面会出现异常。



#### 12.运行截图

运行程序，如下图所示：

- 小窗口模式效果图：

![Android 小窗口播放模式效果图](https://main.qcloudimg.com/raw/8d7dc5f8c6689ee11272ac16ff0dba88.jpg)



- 全屏模式效果图：

![Android 全屏播放模式效果图](https://main.qcloudimg.com/raw/f1c91842e8b749cbc02419eeae072c55.jpg)



- 悬浮窗模式效果图：

![Android 全屏播放模式效果图](https://main.qcloudimg.com/raw/897a0d9aed06f5d977abe3338a8316c2.jpg)



注意：

- 悬浮窗模式：点击播放器内的左上角返回箭头即可启动该模式



## 直播播放

### 如何播放

直播播放需要传入直播地址，常见的直播协议有一下几种：

![格式](https://mc.qcloudimg.com/static/img/94c348ff7f854b481cdab7f5ba793921/image.jpg)



推荐使用 FLV 协议(以 .flv 结尾的播放地址)。在超级播放使用方法如下：

\``` java

SuperPlayerModel superPlayerModel = new SuperPlayerModel();

superPlayerModel.videoURL = "http://5815.liveplay.myqcloud.com/live/5815_89aad37e06ff11e892905cb9018cf0d4.flv";

mSuperPlayerView.playWithMode(superPlayerModel); // 开始播放

\```



### 清晰度无缝切换

在网络较差的情况下，可以适度降低画质，以减少卡顿；反之，网速变好的情况下可以切到更好的画质。

传统切流方式需要重新播放，会导致切换前后画面衔接不上。 超级播放器引入了无缝切换方案，在不中断直播的情况下切到另条流上。



无缝切换前，需要在播放前提供不同清晰度的流地址。



\``` java

SuperPlayerModel superPlayerModel = new SuperPlayerModel();

superPlayerModel.videoURL = "http://5815.liveplay.myqcloud.com/live/5815_89aad37e06ff11e892905cb9018cf0d4.flv";

superPlayerModel.multiVideoURLs = new ArrayList<>(3);

superPlayerModel.multiVideoURLs.add(new SuperPlayerUrl("超清","http://5815.liveplay.myqcloud.com/live/5815_89aad37e06ff11e892905cb9018cf0d4.flv"));

superPlayerModel.multiVideoURLs.add(new SuperPlayerUrl("高清","http://5815.liveplay.myqcloud.com/live/5815_89aad37e06ff11e892905cb9018cf0d4_900.flv"));

superPlayerModel.multiVideoURLs.add(new SuperPlayerUrl("标清","http://5815.liveplay.myqcloud.com/live/5815_89aad37e06ff11e892905cb9018cf0d4_550.flv"));

\```

在播放器中即可看到这几个清晰度，单击即可立即切换。



![直播清晰度](https://main.qcloudimg.com/raw/8cb10273fe2b6df81b36ddb79d0f4890.jpeg)



### 直播时移回看

时移功能是腾讯云推出的特色能力，可以在直播过程中，随时观看回退到任意直播历史时间点，并能在此时间点一直观看直播。非常适合游戏、球赛等互动性不高，但观看连续性较强的场景。



时移的原来是在直播的过程中，后台也在录制，当用户返回观看历史时间点时，等同于观看录制文件。具体原理可参考 [直播时移文档](https://cloud.tencent.com/document/product/267/18472)。



#### 接入准备

接入时移需要在后台打开2处配置：

- 录制：配置时移时长、时移储存时长

- 播放：时移获取元数据



时移功能处于公测申请阶段，如您需要可提交工单申请使用。

#### 开启时移

超级播放器开启时移非常简单，您只需要在播放前配置好appId



\```java

superPlayerModel.appid = 1252463788;

\```



appId在 腾讯云控制台 -> 账号信息 中可以查到。



配置好appId，播放直播流就能在下面看到进度条。往后拖动即可回到指定位置，单击“返回直播”可观看最新直播流。



![](https://main.qcloudimg.com/raw/a3a4a18819aed49b919384b782a13957.jpeg)







## 点播播放

### 如何播放

超级播放器支持两种点播方式，url和fileId。url方式播放与直播播放相同，只需要把直播流url换成点播url。



点播支持mp4、HLS、FLV格式，推荐使用mp4或hls格式。



| 视频格式 | 优点                          | 缺点                              |

| -------- | ------------------------------ | --------------------------------- |

| MP4      | 在PC和手机上兼容性好，存储简单 | 长视频加载较慢                    |

| HLS      | 苹果主推，加载快，支持多码率  | /                                |

| FLV      | /                              | 由Adobe Flash延伸出的格式，不推荐 |



fileId播放需要填写 appId 和 fileId两个变量



\```java

SuperPlayerModel superPlayerModel = new SuperPlayerModel();

superPlayerModel.appid = 1252463788;

superPlayerModel.fileid = "4564972819219071679";

mSuperPlayerView.playWithMode(superPlayerModel); // 开始播放

\```

通过fileId方式播放，播放器界面会显示后台已转码的各个清晰度，并能实现自由切换。



#### fileId获取



fileId在一般是在视频上传后，由服务器返回：

- 1.客户端视频发布后，服务器会返回[fileId](https://cloud.tencent.com/document/product/584/9367#8..E5.8F.91.E5.B8.83.E7.BB.93.E6.9E.9C)到客户端

- 2.服务端视频上传，在[确认上传](https://cloud.tencent.com/document/product/266/9757)的通知中包含对应的fileId



如果文件已存在腾讯云，则可以进入 [点播视频管理](https://console.cloud.tencent.com/video/videolist) ，找到对应的文件。点开后在右侧视频详情中，可以看到appId和fileId。



![视频管理](https://mc.qcloudimg.com/static/img/fcad44c3392b229f3a53d5f8b2c52961/image.png)



### 清晰度无缝切换



通过fileId播放，如果视频有转码，播放器界面已经可以显示多个清晰度。无缝切换作为更好体验方式，在切换时不会明显感觉到重新加载的卡顿。



无缝切换需要转码时指定生成masterPlaylist和IDR对齐，配置后超级播放在播fileId时，就能取到多码率masterPlaylist的视频源地址。使用上和播普通fileId没有区别，超级播放器内部会自动处理多码率流，只需要在后台修改转码参数，修改方法请参考文档 [对视频文件进行处理](https://cloud.tencent.com/document/product/266/9642#.E8.AF.B7.E6.B1.82.E5.8F.82.E6.95.B0.E8.AF.B4.E6.98.8E)。

