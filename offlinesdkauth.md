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
以下token颁布了一个月有效期的token(当前有效期到2017.12.30)，可以用于功能评估。
```
gjratXxPSEOoqB5+iMYraj9VWs7N/Z2ak7rhvIAmEb+PD5kb/NF2b5GlT0XLnRfTjB90VrOWdAnkpCaPEEc2KMO0Sv0pzmOBkdVf5164RaVPPFaRjZyTgPrKC+KeebcbS+tbpuC2ub1MhjqjjC7xAy/+qvMviS8TmalJiYg/OZo=PrjZGIqFjrA3E/FWrm2tu6QgBBCTw5vYR36VxRKgWk6Wct3jFrzn6nU1XHcGxV5xuB7HpTQiiduLPUdve2gNgFN4ApcAx55as68DcdUXXiv+TGEeNwR0lmjFP0YtrqyJJ56Snc/Oc0E+2DN6H5dheb2LqIQ4dDHH/xnqbuyU1kI=
```

> 本token有效期很短，不能用于功能上线

### 3. 离线鉴权上线指导
金山云颁布的离线token具有时效，不建议将token直接写死到代码中。

请在注册用户APP启动时随APP配置下发，用于token失效后更新。