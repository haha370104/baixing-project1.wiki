Welcome to the baixing-project1 wiki!
接口文档
# 1.登陆接口

url：/check_login/

必带参数：phone（字符串），password（字符串）

成功返回：
```json
{
    "position_title":"职位名",
    "emergency_phone":"紧急联系人电话",
    "phone":"自己电话",
    "position_level":"职位",
    "f_department":"1级部门",
    "address":"住址",
    "authority_level":"权限等级（int）",
    "manager_ID":"领导ID（int)",
    "ID":"自己ID（int）",
    "entry_date":"入职日期",
    "token":"token验证",
    "employee_name":"姓名",
    "s_department":"耳机部门"
}
```

失败返回：
```json
{"error_code": 404, "error_result": "账号不存在或密码错误,请重试"}
```
方法：POST
示例成功返回:
```json
{
    "position_title":"嘿嘿",
    "emergency_phone":null,
    "phone":"11111111111",
    "position_level":"助理",
    "f_department":"1级部门",
    "address":null,
    "authority_level":2,
    "manager_ID":null,
    "ID":1,
    "entry_date":"2016-07-07",
    "token":"wcsveuWp8i09Ddjh4AlCzKP2xETOQRkU",
    "employee_name":"嘿嘿嘿",
    "s_department":null
}
```

# 2.添加职员接口

url：/add_staff/

必带参数：name 姓名<br>
phone 手机号<br>
f_department 一级部门<br>
position_title 职位名<br>
authority_level 权限等级<br>
position_level 职务名

选带参数：
emergency_phone 紧急联系人电话<br>
s_department 二级部门<br>
address 地址<br>
manager_ID 直接领导ID<br>

成功返回：
```json
{
    "result":"success"
}
```

失败返回：
```json
{
    "result":"fail"
}
```

权限不足返回：
```json
{"error_reason": "permission denied", "error_code": 403}
```

(ps:后面权限不足返回均与此相同）

示例：同上

# 3.显示二级部门人员

url:/show_team_staff/

必带参数:f_department

成功返回:
```json
{"result": [{"人员详细信息，基本同1，具体看下方示例"}]}
```

权限不足返回:
同上

成功示例：
```json
{
    "result":[
        {
            "ID":1,
            "emergency_phone":null,
            "authority_level":2,
            "manager_ID":null,
            "position_title":"嘿嘿",
            "employee_name":"嘿嘿嘿",
            "phone":"11111111111",
            "address":null,
            "f_department":"1级部门",
            "position_level":"助理",
            "s_department":null,
            "entry_date":"2016-07-07"
        }
    ]
}
```
