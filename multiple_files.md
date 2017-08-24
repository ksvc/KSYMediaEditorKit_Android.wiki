### 多个文件的导入
  
由于多个文件中音视频的config信息可能不一致，需要将文件转码成同一格式的文件并合并成单一的文件。  

短视频提供[KSYTranscodeKit](https://ksvc.github.io/KSYMediaEditorKit_Android/docs/reference/com/ksyun/media/shortvideo/kit/KSYTranscodeKit.html)类进行单个视频的转码  
1.2.x版本以后提供KSYEasyMergeKit进行转码后视频的合成  

Demo中多视频导入转码合成参考[ConfigActivity](https://github.com/ksvc/KSYMediaEditorKit_Android/blob/master/demo/app/src/main/java/com/ksyun/media/shortvideo/demo/ConfigActivity.java)中`startTranscode(final List<Uri> srcFiles)`的相关调用和实现