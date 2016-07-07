Welcome to the baixing-project1 wiki!

接口文档
# 0.权限说明

    '/logout/': 需要已经登录
    '/check_login/': 需要尚未登录
    '/show_staff/': 需要已经登录且有读权限
    '/show_team_staff/': 需要已经登录且有读权限
    '/show_department_staff/': 需要已经登录且有读权限
    '/add_staff/': 需要已经登录且有全部写权限
    '/edit_staff/': 需要已经登录且有全部写权限
    '/delete_staff/': 需要已经登录且有全部写权限
    '/change_password/': 需要已经登录且是写自己
    '/edit_profile/': 需要已经登录且是写自己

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

方法：POST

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

必带参数:
一级部门名 f_department<br>
二级部门名 s_department<br>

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

# 4.查看一级部门员工
url:/show_staff/

必带参数：
一级部门名 f_department<br>

其余同上

# 5.查询所有员工
url:/show_department_staff/<int:start>/<int:size>/

必带参数：start，size
（ps：写在路径中，如/show_department_staff/1/20/，就是从第一条开始，总共输出20条）

其余同上

# 6.修改员工（别人）信息
url:/edit_staff/

必带参数：ID，detail

detail格式为json格式，key参考上方获得的员工信息名，需要一致

成功返回：
```json
{"result": "update success"}
```

失败返回：
```json
{"result": "No such a staff with posted ID"}
```

方法：POST

# 7.删除员工

url:/delete_staff/

必带参数：ID

成功返回：
```json
{"result": "delete success"}
```

失败返回：
```json
{"result": "No such a staff with posted ID"}
```

# 8.修改自己信息

同6

# 9.修改密码

url:/change_password/

必带参数:ID,password

成功返回:
```json
{"result": "change password success"}
```

失败同上

# 10.登出

url:/logout/

无参数

返回
```json
{"result": "success"}
```