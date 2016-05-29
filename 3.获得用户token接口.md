##接口地址
/user/get_user_token

##请求参数

名称|类型|是否必须|默认值|说明
---|---|---|---|---
mobile|string|是||手机号也是用户名
loginPwd|string|是||md5加密过后的密码
registionId|string||极光推送id

##响应结果

名称|类型|一定存在|示例|说明
---|---|---|---|---
code|string|是||手机号也是用户名
token|string||37e3677474b0b5|当code为sucess时返回.有效期为:24小时