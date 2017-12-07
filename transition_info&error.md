### 二、状态和错误回调
KSYMultiEditKit类中提供以下两种回调接口 
- OnInfoListener 包含编辑和合成过程中状态变更事件回调，状态码为正数  
- OnErrorListener 包含编辑和合成过程中错误事件回调，状态码为负数 

#### 2.1 预览编辑阶段  
* 状态码表  

|        名称    	 |       数值      |       含义      |     msgs      |
|------------------|:----------:|-------------------|-------------------|
| SHORTVIDEO_EDIT_PREVIEW_PLAYER_INFO |6|预览播放状态信息|[播放信息](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/KsyMediaPlayerConstants)|  

* 错误码表 

|        名称    	 |       数值      |       含义      |     msgs      |
|------------------|:----------:|-------------------|-------------------|
| SHORTVIDEO_EDIT_PREVIEW_PLAYER_ERROR |-4|预览播放状态信息|[播放信息](https://github.com/ksvc/KSYMediaPlayer_Android/wiki/KsyMediaPlayerConstants)|  

#### 2.2 多段合成阶段

* 状态码表  

|        名称    	 |       数值      |       含义      |     msgs      |
|------------------|:----------:|-------------------|-------------------|
|SHORTVIDEO_COMPOSE_START|1|合成开始|N/A|
|SHORTVIDEO_COMPOSE_FINISHED|2|合成结束|msg[0] 合成后文件路径，一般为合成时传入的文件路径|
|SHORTVIDEO_COMPOSE_ABORTED|3|合成中止|由用户触发中止后，中止结束后的回调|  

* 错误码表  

|        名称    	 |       数值      |       含义      |     msgs      |
|------------------|:----------:|-------------------|-------------------|
|SHORTVIDEO_ERROR_SDK_AUTHFAILED|-1|SDK鉴权失败，无法合成|N/A|
|SHORTVIDEO_ERROR_PUBLISHER_FAILED|-5|publisher失败|具体失败信息，参考下表|
|SHORTVIDEO_ERROR_DECODER_ERROR|-6|解码失败|具体错误类型|

* publisher失败错误类型 

|        名称    	 |       数值      |       含义      |     msgs      |
|------------------|:----------:|-------------------|-------------------|
|SHORTVIDEO_ERROR_COMPOSE_FAILED_UNKNOWN|-4000|文件合成未知错误|N/A|
|SHORTVIDEO_ERROR_COMPOSE_FILE_OPEN_FAILED|-4001|文件合成生成文件失败|N/A|
|SHORTVIDEO_ERROR_COMPOSE_FILE_WRITE_FAILED|-4002|文件合成写文件失败|N/A|
|SHORTVIDEO_ERROR_COMPOSE_FILE_CLOSE_FAILED|-4003|文件合成文件关闭失败|N/A|
|SHORTVIDEO_ERROR_COMPOSE_FILE_FORMAT_NOT_SUPPORTED|-4004|文件合成，文件格式不支持|N/A|  
|SHORTVIDEO_ERROR_COMPOSE_FILE_TITLE_OR_TAIL_FAILED|-4005|片头片尾添加失败|具体失败信息|
