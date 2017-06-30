# 变速 
金山云短视频SDK提供视频变速合成功能，变速范围为0.5～2.0，预览效果在下一次播放时生效 

### 接口使用说明  
* KSYEditKit.setSpeed(): 自由设置变速值（不能超过变速范围）  
* KSYEditKit.getSpeed(): 获取当前变速值  
* KSYEditKit.getMaxSpeed(): 获取支持的最大变速值  
* KSYEditKit.getNormalSpeed(): 获取正常变速值（即不变速，值为1.0） 
* KSYEditKit.getMinSpeed(): 获取支持的最小变速值  
* KSYEditKit.updateSpeed(boolean var1): 根据传入的布尔值进行判断，若为true,当前变速值加0.1，反之减0.1
