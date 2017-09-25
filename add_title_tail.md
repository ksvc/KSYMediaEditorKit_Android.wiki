# 片头片尾  
短视频SDK提供编辑合成时添加片头片尾视频  

编辑后，触发startCompose前将片头片尾的的视频信息设置给SDK，即可以在合成后的视频中增加片头片尾信息  
* 片头片尾的视频参数信息同合成的视频参数配置，因为建议在提供片头或者片尾时，有效信息不要超过合成的配置的分辨率范围  
* 添加片头片尾后，合成后原始视频保存在：通过startCompose(String composeurl)设置的文件路径相同的文件夹下，最终视频路径还是composeurl

## 1. 接口介绍  
```java
 /**
  * 设置片头视频路径
  * @param titleUrl 片头视频路径
  */
public void setTitleUrl(String titleUrl)

 /**
  * 设置片尾视频路径
  * @param titleUrl 片尾视频路径
  */
public void setTitleUrl(String titleUrl)
```  