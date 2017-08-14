## 短视频SDK合成性能测试报告
### 测试环境
* SDK版本：Android短视频SDK 版本、V1.1.2版本；iOS短视频SDK V1.1.0版本
* 机型：

|机型|CPU|
|:-:|:-:|
|三星S8|Exynos8895|
|小米6|高通骁龙835|
|iPhone7|A10|
|||
|小米note2|高通骁龙821性能版|
|乐视Pro3|高通骁龙821|
|iPhone6s|A8|
|||
|魅族MX6|联发科 Helio X20 处理器|
|OPPO r9s plus|高通骁龙652(MSM8976)|
|iPhone6|A7|



* 原始视频：
### 测试方案
* 合成时长：在收到SHORTVIDEO_COMPOSE_FINISHED回调后获取一次系统时间，startCompose前获取一次系统时间，合成时长为两者之差
### 测试结论

