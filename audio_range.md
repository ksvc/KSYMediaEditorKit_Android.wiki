# 音频裁剪 
金山云短视频SDK提供背景音乐裁剪功能，可从任意时间裁剪任意时长的音频片段合成到视频中.Demo中示例了固定时长的背景音乐裁剪，当背景音乐时长大于视频时长时裁剪相同时长进行匹配，可从任意位置开始裁剪。裁剪UI进行了封装，可进行参考。   

### 接口使用说明  
* KSYEditKit.setBGMRanges(long var1, long var3): var1为开始时间，var3是结束时间    
* KSYEditKit.seekBGM(long var1): 只设置开始时间为var1  