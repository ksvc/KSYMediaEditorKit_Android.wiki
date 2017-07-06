| |包名（资源名）|包大小（增量）|
|--|--|--|
|必选库|ksylive.jar + libksylive.so<br>libksyplayer.jar<br>libksysv.jar<br>libksystat.jar<br>isoparser-1.1.22.jar|3.8M（仅含armeabi-v7a平台）<br>16.5M（全平台）|
|必选库|com.ksyun.ks3:ks3androidsdk:1.4.1|300KB，可以不使用功能，但是SDK内部包含了ks3的上传功能因此需要依赖|
|本地资源|水印logo|5KB
|本地资源|贴纸|533KB|
|本地资源|美颜|1.82M|
|第三方资源|FaceUnity|67.42M|

### 1. 功能说明
[KSYMediaEditorKit短视频SDK][KSYMediaEditorKit]内部集成了[直播SDK][ksylive]。[直播SDK][ksylive]提供了录制等底层多媒体处理能力。

这意味着[KSYMediaEditorKit短视频SDK][KSYMediaEditorKit]完整包含了直播功能，并且具备直播、短视频内容的播放。

如果需要使用直播功能，并不需要为**直播推流、播放付出任何apk size代价**。

[KSYMediaEditorKit]:https://github.com/ksvc/KSYMediaEditorKit_Android/
[ksylive]:https://github.com/ksvc/KSYLive_Android

### 2. 体系结构说明
建议只集成armv7a SDK。

在app 启动后检测当前的体系结构，如果是armv5/armv6，则关闭短视频录制入口。

如果只集成了armv7a 路径，需要保证工程Lib路径下以下目录已经删除：
* arm64-v8a
* armeabi
* x86
