Welcome to the baixing-project1 wiki!
接口文档
# 1.登陆接口
url：/check_login/
必带参数：phone（字符串），password（字符串）
成功返回：
```json
{"position_title": "职位名", "emergency_phone": "紧急联系人电话", "phone": "自己电话", "position_level": "职位", "f_department": "1级部门", "address": "住址", "authority_level": "权限等级（int）", "manager_ID": "领导ID（int)", "ID": "自己ID（int）", "entry_date": "入职日期", "token": "token验证", "employee_name": "姓名", "s_department": "耳机部门"}
```

失败返回：
```json
{'error_code': 404, 'error_result': '账号不存在或密码错误,请重试'}
```
方法：POST
示例成功返回:
```json
{"position_title": "\u563f\u563f", "emergency_phone": null, "phone": "11111111111", "position_level": "\u52a9\u7406", "f_department": "1\u7ea7\u90e8\u95e8", "address": null, "authority_level": 2, "manager_ID": null, "ID": 1, "entry_date": "2016-07-07", "token": "wcsveuWp8i09Ddjh4AlCzKP2xETOQRkU", "employee_name": "\u563f\u563f\u563f", "s_department": null}
```