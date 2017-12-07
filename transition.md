## 转场
转场功能是在多个视频中间增加特效以达到平滑过渡的作用  
短视频SDK2.0版本增加转场功能的支持，转场区分为有重叠转场和无重叠转场：

* 重叠转场：两个视频过渡时，特效部分是有两个视频叠加生成的，比如两个5s的视频，当添加一个重叠1s的特效后，理论上合成的视频长度是9s。SDK当前支持的重叠转场特效有：淡入淡出、翻页上、翻页下、翻页左、翻页右
* 无重叠转场：两个视频过渡时，特效部分分别在两个视频的片头和片尾生效，比如两个5s的视频，当添加一个1s的特效后，特写分别作用在前一个视频的最后0.5s和后一个视频的最开始0.5s。SDK目前支持的无重叠转场特效有：模糊、闪白、闪黑

### 一、接口介绍
SDK提供了KSYMultiEditKit类来完成转场的相公功能，包括预览和合成，以下为相关接口介绍

#### 1.1 预览相关介绍

|        接口   	 |       功能      |       参数      |
|------------------|:----------:|-------------------|
|setSrcUrls(List<String> files)| 设置编辑的所有文件路径|待编辑的文件路径| 
|startPreview() |开始预览编辑||
|stopPreview() |停止预览编辑，在预览窗口的onDestroy中调用||
|pausePreview() |暂停预览，在开始合成时调用||
|resumePreview() |暂停预览，合成中止后调用||
|onPause() |暂停预览，在预览窗口的onPause中调用||
|onResume() |暂停预览，在预览窗口的onResume中调用||  

#### 1.2 转场效果设置相关接口  

|        接口   	 |       功能      |       参数      |
|------------------|:----------:|-------------------|
|setTransitionType(int type, int index)| 设置转场类型，转场持续时间为1s|type：转场类型；index：转场作用的位置| 
|setTransitionType(int type, long t, int index)  |设置转场类型，转场持续时间为t|type和index同上，t为转场效果的持续时间|

* 转场type对照表

|        类型   	 |       说明      |       值      |
|------------------|:----------:|-------------------|
|TRANSITION_TYPE_NONE|无转场|0| 
|TRANSITION_TYPE_BLUR|模糊|1|
|TRANSITION_TYPE_FADESINOUT|淡入淡出|2| 
|TRANSITION_TYPE_FLASH_WHITE|闪白|3|
|TRANSITION_TYPE_FLASH_BLACK|闪黑|4|
|TRANSITION_TYPE_PUSH_UP|翻页上|5| 
|TRANSITION_TYPE_PUSH_DOWN|翻页下|6|
|TRANSITION_TYPE_PUSH_LEFT|翻页左|7| 
|TRANSITION_TYPE_PUSH_RIGHT|翻页右|8|  

* 转场index说明  
转场的index有效范围：0～导入视频个数  
例如，导入三个视频则可以添加4个转场效果，idx对应从 0 - 3
```java
     ----track0---- ----track1---- ----track2----
     --           ---            ---           --
     |             |              |             |
     开场         转 场           转 场         收场
```

#### 1.3 多段合成参数相关接口说明  

|        接口   	 |       功能      |       参数      |
|------------------|:----------:|-------------------|
|setTargetSize(int width, int height)| 设置最终文件分辨率|width:宽 height:高| 
|setVideoBitrate(int bitrate)|设置视频码率|单位bps|
|setVideoKBitrate(int kBitrate)|设置视频码率|单位kbps|
|setAudioBitrate(int bitrate)|设置音频码率|单位bps|
|setAudioKBitrate(int kBitrate)|设置音频码率|单位kbps|
|setAudioChannels(int channels)|设置音道数|1～2|
|setEncodeMethod(int encodeMethod)|设置编码方式|软编:3  硬编:2|  
|setAudioSampleRate(int sampleRate)|设置音频采样率||  
|setVideoFps(float fps)|设置视频帧率||  
|setVideoCodecId(int codecId)|视频编码格式|H264编码1 H265编码2|  
|setVideoProfile(int videoProfile) |设置编码性能档次|低功耗:3  平衡:2  高性能:1|  
|setIFrameInterval(float interval) |设置关键帧间隔||  
|setVideoCrf(int crf)|设置CRF，编码质量factor，硬编时不起作用||  
|setScaleMode(int mode) |设置scale模式|最优填充1  填充0  裁剪2|  

#### 1.4 多段合成相关接口说明  

|        接口   	 |       功能      |       参数      |
|------------------|:----------:|-------------------|
|startCompose(String desUrl)| 开始合成|合成后文件存储路径| 
|stopCompose()|中止合成||

### 二、状态和错误回调
KSYMultiEditKit类中提供以下两种回调接口 
- OnInfoListener 包含编辑和合成过程中状态变更事件回调，状态码为正数  
- OnErrorListener 包含编辑和合成过程中错误事件回调，状态码为负数 

#### 2.1 预览编辑阶段  
* 状态码表  

|        名称    	 |       数值      |       含义      |     msgs      |
|------------------|:----------:|-------------------|-------------------|
| SHORTVIDEO_EDIT_PREVIEW_PLAYER_INFO |6|预览播放状态信息|(具体的播放信息)[https://github.com/ksvc/KSYMediaPlayer_Android/wiki/KsyMediaPlayerConstants]|  

* 错误码表 

|        名称    	 |       数值      |       含义      |     msgs      |
|------------------|:----------:|-------------------|-------------------|
| SHORTVIDEO_EDIT_PREVIEW_PLAYER_ERROR |-4|预览播放状态信息|(具体的错误信息)[https://github.com/ksvc/KSYMediaPlayer_Android/wiki/KsyMediaPlayerConstants]|  

#### 2.2 多段合成阶段

* 状态码表  

|        名称    	 |       数值      |       含义      |     msgs      |
|------------------|:----------:|-------------------|-------------------|
|SHORTVIDEO_COMPOSE_START|1|合成开始|N/A|
|SHORTVIDEO_COMPOSE_FINISHED|2|合成结束|msg[0] 合成后文件路径，一般为合成时传入的文件路径|
|SHORTVIDEO_COMPOSE_ABORTED|3|合成中止|由用户触发中止后，中止结束后的回调|  

* 错误码表  

|        名称    	 |       数值      |       含义      |     msgs      |
|------------------|:----------:|-------------------|-------------------|
|SHORTVIDEO_ERROR_SDK_AUTHFAILED|-1|SDK鉴权失败，无法合成|N/A|
|SHORTVIDEO_ERROR_PUBLISHER_FAILED|-5|publisher失败|具体失败信息，参考下表|
|SHORTVIDEO_ERROR_DECODER_ERROR|-6|解码失败|具体错误类型|

* publisher失败错误类型 

|        名称    	 |       数值      |       含义      |     msgs      |
|SHORTVIDEO_ERROR_COMPOSE_FAILED_UNKNOWN|-4000|文件合成未知错误|N/A|
|SHORTVIDEO_ERROR_COMPOSE_FILE_OPEN_FAILED|-4001|文件合成生成文件失败|N/A|
|SHORTVIDEO_ERROR_COMPOSE_FILE_WRITE_FAILED|-4002|文件合成写文件失败|N/A|
|SHORTVIDEO_ERROR_COMPOSE_FILE_CLOSE_FAILED|-4003|文件合成文件关闭失败|N/A|
|SHORTVIDEO_ERROR_COMPOSE_FILE_FORMAT_NOT_SUPPORTED|-4004|文件合成，文件格式不支持|N/A|  
|SHORTVIDEO_ERROR_COMPOSE_FILE_TITLE_OR_TAIL_FAILED|-4005|片头片尾添加失败|具体失败信息|

### 三、转场功能使用说明  
Demo中提供了以下几个类用于完成转场功能的展示 
* MultiImportActivity: 多段导入预览窗口，窗口展示了多个文件的预览及在文件中添加转场后的效果展示
* TransitionTypeAdapter:转场类型选择器
* TransitionAdapter:转场位置选择器  

以Demo的操作场景为例说明转场设置的操作步骤：
>默认demo展示无转场效果
1 选择转场位置  
```java
  mTransitionAdapter.setTransitionItemListener(new TransitionAdapter.OnTransitionItemListener() {
            @Override
            public void transitionSelected(int index) {
                //当前去除了片头片尾滤镜，因此需要在index基础上加1
                mTransitionIndex = index + 1;
        });
```  
2 选择转场类型并设置转场type给SDK  
 ```java
 mTransitionTypeAdapter.setOnItemClickListener(new TransitionTypeAdapter.OnItemClickListener() {
            @Override
            public void onClick(int curIndex, int preIndex) {
                mTransitionType = curIndex;
                mKSYTransitionsKit.setTransitionType(mTransitionType, mTransitionIndex);
            }
        });
``` 
3  编辑完转场效果后，设置合成参数  
 ```java
 mKSYTransitionsKit.setEncodeMethod(mConfigParams.encodeMethod);
        mKSYTransitionsKit.setTargetSize(mConfigParams.width, mConfigParams.height);
        mKSYTransitionsKit.setVideoKBitrate(mConfigParams.videoBitrate);
        mKSYTransitionsKit.setAudioKBitrate(mConfigParams.audioBitrate);
        mKSYTransitionsKit.setAudioChannels(mConfigParams.audioChannel);
        mKSYTransitionsKit.setAudioSampleRate(mConfigParams.audioSampleRate);
        mKSYTransitionsKit.setVideoFps(mConfigParams.fps);
        mKSYTransitionsKit.setScaleMode(ImgTexScaleFilter.SCALING_MODE_BEST_FIT);
        mKSYTransitionsKit.setVideoDecodeMethod(mConfigParams.decodeMethod);
 ``` 

3  开始合成  
 ```java
        String outputFile = getFilesImportFolder() + "/outputFile" +
                System.currentTimeMillis() + ".mp4";
        mKSYTransitionsKit.startCompose(outputFile); 
 ```   

4 接收到合成开始消息回调，显示合成进度dialog 
 ```java
       //建议暂停预览
       mKSYTransitionsKit.pausePreview();
       showProgressDialog();
 ``` 
5 Timer更新合成进度
 ```java
 mTimer = new Timer();
        mTimer.schedule(new TimerTask() {
            @Override
            public void run() {
                if (mKSYTransitionsKit != null && mComposeProgressDialog != null) {
                    KSYMultiEditKit.ComposeProgressInfo progressInfo = mKSYTransitionsKit
                            .getProgressInfo();
                    if (mComposeProgressDialog != null) {
                        mComposeProgressDialog.updateProgress((int) progressInfo.progress,
                                progressInfo.fileIdx);
                    }
                }
            }
        }, 500, 50);
 ``` 
6 接收到合成结束消息，关闭进度Dialog，进行下一步操作  
 ```java
                   if (mComposeProgressDialog != null) {
                        mComposeProgressDialog.dismiss();
                        mComposeProgressDialog = null;
                    }
                    MultiImportActivity.this.finish();
                    if (!TextUtils.isEmpty(msg)) {
                        EditActivity.startActivity(MultiImportActivity.this, msg);
                    }
 ```