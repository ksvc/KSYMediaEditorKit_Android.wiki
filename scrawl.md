## 涂鸦
短视频1.5.3版本后支持涂鸦功能，涂鸦功能区分为：
* 录制时涂鸦
* 编辑时涂鸦

### 1. 录制涂鸦  
录制的涂鸦方案采取讲涂鸦绘制的View叠加到视频上来实现，同金山云画笔推流的方案，详细移步[画笔推流](https://github.com/ksvc/KSYStreamer_Android/wiki/View_Streaming)

### 2. 编辑涂鸦  
编辑合成的涂鸦方案，也是将涂鸦后的View叠加到视频上来实现  
> 编辑涂鸦不能记录涂鸦轨迹，只能将涂鸦后的成品叠加到合成后的视频上  

### 2.1 使用方法  
1. 创建所需叠加的View放在预览View之上.   
>Demo中使用了一个第三方封装好的[PaintView](https://github.com/LiuHongtao/PaintView)来实现手绘功能  

2. 将View设置给SDK即可  
```java
    mEditKit.addPaintView(mPaintView);
```  
### 2.2 PaintView 编译预览使用指南  
1. 在gradle中添加依赖  
```gradle  
    compile 'com.lht:paintview:1.17'
```
2. 添加PaintView控件到预览View之上  
```xml
      <com.lht.paintview.PaintView
             android:id="@+id/edit_paint_view"
             android:layout_width="fill_parent"
             android:layout_height="fill_parent"
             android:layout_gravity="center"/>
```  
3. 启动或者停止绘制  
根据App的需求，在合适的时候允许绘制，比如在Demo中切换到涂鸦的功能项时才会允许绘制，否则不允许绘制并保留之前绘制的内容在view之上    
```xml
    //true，可以在View之上绘制，false不可以在View之上绘制  
    mPaintView.setPaintEnable(false);
```   
4. 设置绘制参数  
```java
    mPainView.setBgColor(Color.TRANSPARENT); //设置绘制背景色为透明
    mPainView.setStrokeWidth(mCurrentSize);  //设置画笔宽度  
    mPainView.setGestureEnable(false);  //设置是否允许识别手势  
    mPainView.setColor(mCurrentColor); //设置画笔颜色  
```  
5. 清楚所有绘制内容  
```java  
mPainView.clear();
```    
6. 清楚上一次绘制内容
```java  
mPainView.undo();
``` 