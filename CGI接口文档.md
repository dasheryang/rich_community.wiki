#CGI接口文档

# 应用模块描述
个人信息

* [/profile](#获取个人资料)
* /profile/edit
* =======================

关系链数据

* [/relation/follower_list](#查看用户粉丝列表)
* /relation/following_list
* /relation/add
* /relation/delete
* =======================

聚合消息（Feed）

* [/feed](#获取时间轴信息列表)
* =======================

通用服务配置

* [/config/templates](#获取视频编辑模板)
* 
* =======================

相册照片服务

* /image/upload
* /image/get
* =======================

视频服务

* /video/upload
* /video/get
* =======================

内容服务

* /like/add
* /like/delete
* /like/list
* /comment/add
* /comment/delete
* /comment/get
* =======================

## 1. 个人信息

### 获取个人资料
请求
```
GET
/profile
```

参数
* 无

响应
```
/profile
```

### 修改个人资料
请求地址
```
POST
/profile/edit
```

参数
* nick 用户昵称

响应
```
```

## 2. 关系链数据
### 查看用户粉丝列表
请求地址
```
GET
/relation/follower_list
```


参数
* 无

响应
```
```

### 查看用户关注列表
请求地址
```
GET
/relation/following_list
```


参数
* 无

响应
```
```

### 添加关注
请求地址
```
POST
/relation/add
```


参数
* target_uid 指定希望关注的用户id

响应
```
```

### 取消关注
请求地址
```
POST
/relation/delete
```


参数
* target_uid 指定希望关注的用户id

响应
```
```

## 3. 聚合消息

## 4. 通用服务配置

## 5. 相册照片服务

## 6. 视频服务