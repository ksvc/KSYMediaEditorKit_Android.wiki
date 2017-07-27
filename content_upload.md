## 短视频生成内容  

短视频SDK产出以下内容给App：
* 普通录制视频
* 断点拍摄后视频  
* 编辑后成后视频  

所有视频内容，App均能拿到视频路径  
同时短视频SDK提供接口对可以将视频上传到KS3  

### 录制视频  
1. 普通录制，在录制开始的接口中需要设置视频录制路径，该路径即为录制后视频文件路径  
```java
//recordUrl即为录制后视频路径  
boolean startRecord(String recordUrl)
``` 
2. 断点拍摄，在断点拍摄结束的接口中需要设置录制合成的视频路径，该路径即为断点拍摄合成后生成的视频路径  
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
### 编辑合成后视频  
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
### 视频上传  
SDK对ks3上传做了基本封装，您也可以参考[ks3](https://www.ksyun.com/proservice/storage_service)官网自己处理  

1. 准备内容     
`KS3ClientWrap.KS3UploadInfo` 通过该上传数据类，准备上传必要信息  
```java 
               String mineType = FileUtils.getMimeType(new File(mLocalPath));
                StringBuilder objectKey = new StringBuilder(getPackageName() +
                        "/" + System.currentTimeMillis());
                if (mineType == FileUtils.MINE_TYPE_MP4) {
                    objectKey.append(".mp4");
                } else if (mineType == FileUtils.MINE_TYPE_GIF) {
                    objectKey.append(".gif");
                }
                mCurObjectKey = objectKey.toString();
                //上传必要信息：bucket（ks3项目相关bucket）,objectkey(文件名)，及PutObjectResponseHandler(上传过程回调)
                KS3ClientWrap.KS3UploadInfo bucketInfo = new KS3ClientWrap.KS3UploadInfo
                        ("ksvsdemo", mCurObjectKey, mPutObjectResponseHandler);
```  

2. 触发上传   
调用KS3ClientWrap的putObject接口来触发上传，并在KS3ClientWrap.OnGetAuthInfoListener的回调中完成上传的鉴权  
```java
   /**
     * upload file to KS3 Server
     *
     * @param bucketInfo               the params using Ks3Client
     * @param path                     the file path which need to upload
     * @param putObjectResponseHandler upload process callback
     * @param onGetAuthInfoListener    get Ks3's token callback
     */
    public void putObject(KS3UploadInfo bucketInfo, String path,
                          PutObjectResponseHandler putObjectResponseHandler,
                          OnGetAuthInfoListener onGetAuthInfoListener) 
```
示例代码：
```java 
 //调用SDK内部接口触发上传
               //mEditKit.getKS3ClientWrap()获取ks3上传工具类实例
               //mLocalPath 上传文件的本地路径  
               //上传鉴权回调
                mEditKit.getKS3ClientWrap().putObject(bucketInfo, mLocalPath,
                        mPutObjectResponseHandler, new KS3ClientWrap.OnGetAuthInfoListener() {
                            @Override
                            public KS3ClientWrap.KS3AuthInfo onGetAuthInfo(String s, String s1, String s2, String s3, String s4, String s5) {

                                if (mTokenTask == null) {
                                    mTokenTask = new KS3TokenTask(getApplicationContext());
                                }
                                //获取鉴权token
                                KS3ClientWrap.KS3AuthInfo authInfo = mTokenTask.requsetTokenToAppServer(s, s1,
                                        s2, s3, s4, s5);

                                return authInfo;
                            }
                        });

```   

> KS3TokenTask鉴权的AppServer地址为demo使用的临时地址，不可用于上线，服务器实现参考[server](https://github.com/ksvc/KSYMediaEditorKit_iOS/tree/master/server)

### 编辑合成后视频自动上传  
您可在回调ShortVideoConstants.SHORTVIDEO_COMPOSE_FINISHED中，自动触发视频上传，只需要返回上传需要的数据信息`KS3ClientWrap.KS3UploadInfo`即可  
示例代码：
```java 
 private KSYEditKit.OnInfoListener mOnInfoListener = new KSYEditKit.OnInfoListener() {
        @Override
        public Object onInfo(int type, String... msgs) {
            Log.d(TAG, "on info:" + type);
            switch (type) {
                case ShortVideoConstants.SHORTVIDEO_COMPOSE_FINISHED: {
                    // 可在此处触发sdk将合成后文件上传到ks3，示例代码如下：
                    //上传必要信息：bucket,objectkey，及PutObjectResponseHandler上传过程回调
                    String mineType = FileUtils.getMimeType(new File(msgs[0]));
                    StringBuilder objectKey = new StringBuilder(getPackageName() +
                            "/" + System.currentTimeMillis());
                    if (mineType == FileUtils.MINE_TYPE_MP4) {
                        objectKey.append(".mp4");
                    } else if (mineType == FileUtils.MINE_TYPE_GIF) {
                        objectKey.append(".gif");
                    }
                    mCurObjectKey = objectKey.toString();
                    KS3ClientWrap.KS3UploadInfo bucketInfo = new KS3ClientWrap.KS3UploadInfo
                            ("ksvsdemo", mCurObjectKey, mPutObjectResponseHandler);
                    return bucketInfo;
                ......
             }
          }
     }
```