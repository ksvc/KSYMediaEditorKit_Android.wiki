编辑阶段只提供预览，生成实际的带音视频特效的视频文件是在合成阶段。合成阶段可以设置音频的编码参数等。

* [目标文件路径](#目标文件路径)  
* [视频码率](#视频码率)  
* [音频码率](#音频码率)  
* [视频分辨率](#视频分辨率)
* [视频编码模式](#视频编码模式)
* [视频编码profile](#视频编码profile)
* [音频编码profile](#音频编码profile)
* [合成视频帧率](#视频帧率)
* [音频采样率](#音频采样率)

### 目标文件路径  
* 设置目标文件路径  
例如：/sdcard/ksy_sv_compose_test/compose.mp4 或 /sdcard/ksy_sv_compose_test/compose.gif

### 视频码率  
* 设置视频码率：[setVideoKBitrate(int kbps)]或者[setVideoBitrate(int bps)]

### 音频码率 
* 设置音频频码率：[setAudioKBitrate(int kbps)]或者[setAudioBitrate(int bps)]

### 视频分辨率
* 自定义分辨率设置：[setTargetResolution (int width, int height)]

### 视频编码模式


