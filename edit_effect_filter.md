## 特效滤镜  
SDK2.2.0版本新增特效滤镜功能，即可以将滤镜添加到编辑视频的某个时间段内  
可将[内置滤镜](https://github.com/ksvc/KSYStreamer_Android/wiki/style_filter)和[美颜](https://github.com/ksvc/KSYStreamer_Android/wiki/Video_Filter_Inner)或者[自定义的滤镜](https://github.com/ksvc/KSYStreamer_Android/wiki/Video_Filter)或者[GPU滤镜](https://github.com/ksvc/KSYStreamer_Android/wiki/GPUImageFilter)以时间片段的方式添加到编辑的视频上。  
此外，SDK新增了几种特效滤镜：[抖动](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/imgtex/ImgShakeZoomFilter.html)、[冲击波](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/imgtex/ImgShakeColorFilter.html)、[灵魂出窍](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/imgtex/ImgShakeShockWaveFilter.html)
  
### 接口说明  
#### 1. 特效数据类  

|        类名    	 |       说明      |
|:------------------:|:---------------:|
|[TimerEffectInfo](https://ksvc.github.io/KSYMediaEditorKit_Android/docs/reference/com/ksyun/media/shortvideo/timereffect/TimerEffectInfo.html)|通过该类传递特效相关信息给SDK|
|[ITimerEffectData](https://ksvc.github.io/KSYMediaEditorKit_Android/docs/reference/com/ksyun/media/shortvideo/timereffect/ITimerEffectData.html)| 需要添加的特效接口类，是TimerEffectInfo的成员，如添加滤镜，则new TimerEffectFilter|
|[TimerEffectFilter](https://ksvc.github.io/KSYMediaEditorKit_Android/docs/reference/com/ksyun/media/shortvideo/timereffect/TimerEffectFilter.html)|特效滤镜实体类，传递实际的滤镜实例|  

[TimerEffectInfo](https://ksvc.github.io/KSYMediaEditorKit_Android/docs/reference/com/ksyun/media/shortvideo/timereffect/TimerEffectInfo.html) 成员详细介绍  

|        名称    	 |       类型      |       说明      |
|:------------------:|:---------------:|:---------------:|
|id|int|特效唯一标识，添加特效后，由SDK返回|
|effectData|ITimerEffectData|具体的特效类型数据类，比如TimerEffectFilter|
|startTime|long|特效开始时间|
|endTime|long|特效结束时间|

#### 2. 增加特效滤镜
[TimerEffectInfo](https://ksvc.github.io/KSYMediaEditorKit_Android/docs/reference/com/ksyun/media/shortvideo/kit/KSYEditKit.html#addTimerEffectFilter)

通过该接口增加一个特效滤镜，接口返回特效的唯一标识  
```java
    /**
     * 增加一个特效
     * @param effectInfo 特效详细信息
     * @return  int 特效唯一标识id
     */
    public int addTimerEffectFilter(TimerEffectInfo effectInfo)  
```
代码示例  
```java
//创建滤镜实例  
ImgShakeZoomFilter filterBase = new ImgShakeZoomFilter(mEditKit.getGLRender());
//创建特效数据类  
TimerEffectInfo effectInfo = new TimerEffectInfo(mEditKit.getEditPreviewCurrentPosition(),
                        mEditPreviewDuration, new TimerEffectFilter(filterBase));
mEditKit.addTimerEffectFilter(effectInfo);
```  
#### 3. 更新特效滤镜结束时间[updateTimerEffectEndTime](https://ksvc.github.io/KSYMediaEditorKit_Android/docs/reference/com/ksyun/media/shortvideo/kit/KSYEditKit.html)
如果在添加特效时，并不能确定特效的结束时间，可通过该接口更新特效的结束时间  
```java
  /**
     * 更新滤镜的结束事件
     *
     * @param id      待更新滤镜的唯一标识，在addTimerEffectFilter时产生
     * @param endTime 更新后的结束时间
     */
    public void updateTimerEffectEndTime(int id, long endTime) 
```  

#### 4. 删除某一个特效滤镜  [removeTimerEffectFilter](https://ksvc.github.io/KSYMediaEditorKit_Android/docs/reference/com/ksyun/media/shortvideo/kit/KSYEditKit.html#removeTimerEffectFilter(int))  
```java
 /**
     * 移除特效滤镜
     *
     * @param index 移除滤镜的唯一标识，在addTimerEffectFilter产生
     */
    public void removeTimerEffectFilter(int index) {
```  

#### 5.删除所有特效滤镜[removeAllTimeEffectFilter](https://ksvc.github.io/KSYMediaEditorKit_Android/docs/reference/com/ksyun/media/shortvideo/kit/KSYEditKit.html#removeAllTimeEffectFilter())
```java
//移除所有特效滤镜  
public void removeAllTimeEffectFilter()
```     
### 滤镜对应关系  

|        名称    	 |       类      |     
|:------------------:|:---------------:|
|抖动|ImgShakeColorFilter|
|灵魂出窍|ImgShakeZoomFilter|
|冲击波|ImgShakeShockWaveFilter|
|闪电|ImgBeautySpecialEffectsFilter(ImgBeautySpecialEffectsFilter.KSY_SPECIAL_EFFECT_LIGHTING)|
|Black magic|GPUImageSobelEdgeDetection|
|70s|ImgShake70sFilter|
|幻觉|ImgShakeIllusionFilter|
|X-Single|ImgShaderXSingleFilter|