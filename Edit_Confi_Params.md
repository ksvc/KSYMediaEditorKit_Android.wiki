SDK提供[KSYEditKit](https://ksvc.github.io/KSYMediaEditorKit_Android/docs/reference/com/ksyun/media/shortvideo/kit/KSYEditKit.html)来实现编辑的相关功能  
初始化参数设置方式为：  KSYEditKit类的setXXX接口  

***

# 1. 编辑前必须设置的参数：  
* [编辑文件路径](#编辑文件路径)  
* [编辑预览View](#编辑预览View)  

### 编辑文件路径  
待编辑的文件路径，可以为本地地址，也可以为本地地址 
例如："/sdcard/test.mp4"  or  "http://xxxxx"  
> 文件格式只支持mp4、3gpp、mov，否则会抛出异常  

设置接口:[setEditPreviewUrl](https://ksvc.github.io/KSYMediaEditorKit_Android/docs/reference/com/ksyun/media/shortvideo/kit/KSYEditKit.html#setEditPreviewUrl(java.lang.String))编辑过程中不能修改地址  

### 编辑预览View  
编辑显示的预览区域，可以为GLSurfaceView，也可以为TextureView  

设置接口:[setDisplayPreview](https://ksvc.github.io/KSYMediaEditorKit_Android/docs/reference/com/ksyun/media/shortvideo/kit/KSYEditKit.html#setDisplayPreview(GLSurfaceView))

# 2. 编辑过程中可动态调整参数（Demo中EditActivity）
* 美颜切换：  
参考Demo中initBeautyUI函数中onItemSelected;
* 美声及其它音频滤镜切换：  
参考Demo中addAudioFilter函数;
* 背景音切换：  
参考Demo中onBgmMusicClick函数;
* 水印切换（只支持图片水印）：  
参考demo中onWaterMarkLogoClick函数；  


