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
以下token颁布了一个月有效期的token(当前有效期到2017.11.30)，可以用于功能评估。
```
PZW9NKlViw9MG5i9jTjfyROMO4Dp3ymy5BK71UIgg3+avfS9GPoplkD2Jy43uG8iqHn+/adpMNC4nsTpjzP5KhW/sQyAIGOcxrwpR25VIjC/EzY7OHLBKtK2Bm61hSopW3apQfxoVn7mV69+GAv9I8rbr49QraGQdBfOl3cCYq4=gPpGahJUP9bHh/jgxP6zWhohE4vJH5wuvquC6MN3HLB5+nfWm2odhq3e7kirx0lL0E0YPmqOJd+xvrKgrAeSBHIgak2Gn+309tSsXKkzeqycajam8l4ZLArhIUWp5g6dD9XJhHIyeHFcy5pQEDYyF7hXiAHM11sfEa7VnyDyTPQ=
```

> 本token有效期很短，不能用于功能上线

### 3. 离线鉴权上线指导
金山云颁布的离线token具有时效，不建议将token直接写死到代码中。

请在注册用户APP启动时随APP配置下发，用于token失效后更新。
