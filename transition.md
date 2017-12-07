## 转场
转场功能是在多个视频中间增加特效以达到平滑过渡的作用  
短视频SDK2.0版本增加转场功能的支持，转场区分为有重叠转场和无重叠转场：

* 重叠转场：两个视频过渡时，特效部分是有两个视频叠加生成的，比如两个5s的视频，当添加一个重叠1s的特效后，理论上合成的视频长度是9s。SDK当前支持的重叠转场特效有：淡入淡出、翻页上、翻页下、翻页左、翻页右
* 无重叠转场：两个视频过渡时，特效部分分别在两个视频的片头和片尾生效，比如两个5s的视频，当添加一个1s的特效后，特写分别作用在前一个视频的最后0.5s和后一个视频的最开始0.5s。SDK目前支持的无重叠转场特效有：模糊、闪白、闪黑 

效果展示(TODO)：

### 一、[接口介绍](https://github.com/ksvc/KSYMediaEditorKit_Android/wiki/transition_interface)
### 二、[状态和错误回调](https://github.com/ksvc/KSYMediaEditorKit_Android/wiki/transition_info&error)
### 二、[转场功能使用说明](https://github.com/ksvc/KSYMediaEditorKit_Android/wiki/transition_demo)