## 短视频生成内容  

短视频SDK产出以下内容给App：
* 普通录制视频
* 断点拍摄后视频  
* 编辑后成后视频  

所有视频内容，App均能拿到视频路径  
同时短视频SDK提供接口对可以将视频上传到KS3  

### 1. 录制视频  
### 1.1 普通录制  
在录制开始的接口中需要设置视频录制路径，该路径即为录制后视频文件路径  

```java
//recordUrl即为录制后视频路径  
boolean startRecord(String recordUrl)
``` 
### 1.2 断点拍摄
在断点拍摄结束的接口中需要设置录制合成的视频路径，该路径即为断点拍摄合成后生成的视频路径  
同时在断点拍摄结束的回调中，也返回了合成后的视频路径  
```java
 /**
     * 停止断点拍摄
     * @param outputFile 最终生成的文件路径
     * @param listener  文件合成结束回调
     */
    void stopRecord(final String outputFile, final MegerFilesFinishedListener listener)
```   
```java
 public interface MergeFilesFinishedListener {
        //filePath 为合成后视频路径  
        void onFinished(String filePath);
    }
``` 
### 2. 编辑合成后视频  
编辑结束后，开始合成的接口会要求输入合成视频的输出路径，该路径即为合成视频文件的路径  
同时，合成结束的回调中，也会返回合成后视频路径

```java
    /**
     * 开始合成
     *
     * @param desUrl 合成后视频的存储路径  
     */
    public void startCompose(String desUrl) {
```  
```java 
 private KSYEditKit.OnInfoListener mOnInfoListener = new KSYEditKit.OnInfoListener() {
        @Override
        public Object onInfo(int type, String... msgs) {
            Log.d(TAG, "on info:" + type);
            switch (type) {
                case ShortVideoConstants.SHORTVIDEO_COMPOSE_FINISHED: {
                  //msg[0]即为合成后文件路径 
                  break;
                default:
                  break;
              }
            }
        }
```