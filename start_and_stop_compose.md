## 开始合成

``` java
mEditKit.startCompose(destUrl); //其中destUrl为目标文件地址
```  

## 停止合成

``` java
mEditKit.stopCompose();
```
## 获取合成进度

``` java
int progress = mEditKit.getProgress();
```

## 获取合成成功和失败消息
``` java
    mEditKit.setOnInfoListener(mOnInfoListener);


    private KSYEditKit.OnInfoListener mOnInfoListener = new KSYEditKit.OnInfoListener() {
        @Override
        public Object onInfo(int type, String... msgs) {
            Log.d(TAG, "on info:" + type);
            switch (type) {

                case ShortVideoConstants.SHORTVIDEO_EDIT_PREPARED:
                    //视频元信息解析成功
                    mEditPreviewDuration = mEditKit.getEditDuration();
                    initSeekBar();
                    initThumbnailAdapter();
                    break;
                case ShortVideoConstants.SHORTVIDEO_COMPOSE_START: {
                    //合成开始
                    mEditKit.pauseEditPreview();
                    mBeautySpinner.setSelection(0);
                    if (mComposeAlertDialog != null) {
                        mComposeAlertDialog.setCancelable(false);
                        mComposeAlertDialog.show();
                        mComposeAlertDialog.composeStarted();
                    }
                    return null;
                }
                case ShortVideoConstants.SHORTVIDEO_COMPOSE_FINISHED: {
                    //合成结束
                    mAudioReverbSpinner.setSelection(0);
                    mAudioEffectSpinner.setSelection(0);
                    if (mComposeAlertDialog != null) {
                        mComposeAlertDialog.composeFinished(msgs[0]);
                        mComposeFinished = true;
                    }
                    //上传必要信息：bucket,objectkey，及PutObjectResponseHandler上传过程回调
                    mCurObjectKey = getPackageName() + "/" + System.currentTimeMillis();
                    KS3ClientWrap.KS3UploadInfo bucketInfo = new KS3ClientWrap.KS3UploadInfo
                            ("ksvsdemo", mCurObjectKey, mPutObjectResponseHandler);
                    return bucketInfo;
                }
                case ShortVideoConstants.SHORTVIDEO_COMPOSE_ABORTED:
                    //合成异常
                    break;
                case ShortVideoConstants.SHORTVIDEO_GET_KS3AUTH: {
                    //需要鉴权
                    if (msgs.length == 6) {
                        if (mTokenTask == null) {
                            mTokenTask = new KS3TokenTask(getApplicationContext());
                        }

                        return mTokenTask.requsetTokenToAppServer(msgs[0], msgs[1],
                                msgs[2], msgs[3], msgs[4], msgs[5]);
                    } else {
                        return null;
                    }
                }
                default:
                    return null;
            }
            return null;
        }
    };
```
