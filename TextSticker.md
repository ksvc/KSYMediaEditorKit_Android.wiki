# 编辑字幕 
金山云短视频SDK提供字幕功能，支持在编辑部分添加字幕，并最终生合成到视频中
字幕提供旋转、缩放、移动位置等功能    
`当前版本字幕不支持添加多个`

### 关键类说明  
1. KSYTextView字幕预览控件，提供字幕的预览、添加、删除功能  （SDK内部提供）
2. StickerHelpBoxInfo字幕辅助区域的画笔，用于提供字幕辅助区域的删除、旋转按钮及辅助区域绘制Paint （SDK内部提供）
3. StickerAdapter字幕背景列表适配器 （Demo示例）
4. ColorPicker 字幕颜色选择器（Demo示例）

### 字幕功能说明  
1. 添加预览字幕view  
在编辑预览的xml中添加KSYStickerView控件来进行贴纸的预览，并需要将该对象设置给SDK内部  
``` java
    //xml中添加控件
        <com.ksyun.media.shortvideo.view.KSYTextView
            android:id="@+id/text_panel"
            android:layout_width="fill_parent"
            android:layout_height="fill_parent"
            android:layout_gravity="center"
            android:visibility="gone"/>
    //获取控件实例
    mTextView = (KSYStickerView) findViewById(R.id.text_panel);   
```  
2. 初始化相关配置  
在添加字幕前需要调用initView进行初始化  
``` java
        //字幕画笔信息
        KSYTextView.DrawTextParams textParams = new KSYTextView.DrawTextParams();
        textParams.textPaint = new TextPaint();
        textParams.textPaint.setTextSize(mTextView.getTextSize());  //字体大小
        textParams.textPaint.setColor(Color.WHITE);  //字体颜色
        textParams.textPaint.setTextAlign(Paint.Align.LEFT);  //文字对齐方式
        textParams.textPaint.setStyle(Paint.Style.FILL);  //文字样式
        textParams.textPaint.setAntiAlias(true); //抗锯齿
        textParams.autoNewLine = false;  //是否自动换行
        textParams.bitmap = null;   //字幕背景图
        //初始化，mTextInput为字幕文字的输入框控件
        mTextView.initView(textParams, mStickerHelpBoxInfo,
                mTextInput);
       //点击字幕区域回调
        mTextView.setTextRectSelected(mTextRectSelected);
       //字幕颜色选择器
        mColorPicker = new ColorPicker(this, 255, 255, 255);
        mTextColorSelect.setOnClickListener(mButtonObserver);
```   

3. 字幕view设置给SDK  
``` java
 mEditKit.addTextStickerView(mTextView);
``` 

2. 添加字幕  
``` java
调用setText即可修改字幕内容  
 private TextWatcher mTextInputChangedListener = new TextWatcher() {
        @Override
        public void beforeTextChanged(CharSequence charSequence, int i, int i1, int i2) {

        }

        @Override
        public void onTextChanged(CharSequence charSequence, int i, int i1, int i2) {

        }

        @Override
        public void afterTextChanged(Editable editable) {
            String text = editable.toString().trim();
            //输入字幕内容
            mTextView.setText(text);
        }
    };
``` 

3. 删除字幕    
若输入的字幕内容为空串则不会有相应的字幕生成  

4. 修改字幕颜色  
调用接口setTextColor(int)即可修改字幕颜色  
``` java
   private void changeTextColor(int newColor) {
        mTextColorSelect.setBackgroundColor(newColor);
        mTextView.setTextColor(newColor);
    }
```  

5. 更新字幕背景信息  
调用接口updateTextParams即可更新字幕配置信息 
``` java
            KSYTextView.DrawTextParams textParams = new KSYTextView.DrawTextParams();
            textParams.textPaint = null;  //使用默认或者之前设置的画笔
            textParams.autoNewLine = false;
            if(path.contains("5")) {
                textParams.text_left_padding = 105;  //设置字幕可写区域距离背景左边的距离
                textParams.text_right_padding = 104; //设置字幕可写区域距离背景右边的距离
                textParams.text_top_padding = 89; //设置字幕可写区域距离背景上边的距离
                textParams.text_bottom_padding = 66; //设置字幕可写区域距离背景下边的距离
            }
            textParams.bitmap = getImageFromAssetsFile(path);
            mTextView.updateTextParams(textParams);
``` 
