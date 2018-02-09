## SDK离线鉴权
### 1. API接口说明
#### 1.1 token设置
离线鉴权设置鉴权信息接口
```
    public void setAuthInfo(String token);
```
#### 1.2 触发鉴权
```
    public void checkAuth()
```
### 2. 测试token
以下token颁布了一个月有效期的token(当前有效期到2018.1.30)，可以用于功能评估。
```
UWgJJk4ma+B6rtMlc3X8n9Quiv/FAHbJRY28ywf2+jLmcndvQcT0qi+r+PBt3qygQx64JLBNBngDRTJw4uYdWp5uS6YnlSmgNBOTgqPp90qZ/oeHovqIQBuzWZLUMjpIvTGnGIHdmzgwu3+QblT1k93TD5Y8yciV1HdooswTf50=q3pHnLj0lGB/AXahpfMz3fEbsk07PGL5+CvMBO15SkfHF9juBc4X6cWJQUjlZVA1caGSYNUcFE6hwo0o2LTDFsh47U90ceR7ekz8fpx0ceN+BYlKIGdpqrckH+yGvDgyQb9TFcak/4/ahnrPdMweJMBtBiwGTC/bAimPgROsLP8=
```

> 本token有效期很短，不能用于功能上线

### 3. 离线鉴权上线指导
金山云颁布的离线token具有时效，不建议将token直接写死到代码中。

请在注册用户APP启动时随APP配置下发，用于token失效后更新。