# 云导播台API(LSP API)

# 基本概念

## 延时直播

根据《广播电视安全播出管理规定》，广播电台、电视台直播节目应当具备必要的延时手段和应急措施，加强对节目的监听监看，监督参与直播的人员遵守直播管理制度和技术设备操作规范。<br/> 
所以，延时直播是为了更好的控制观众看到的直播内容而人为设置输出延时，以便必要时紧急切换，并处理掉不恰当内容的一种常见的节目直播方式。
## 实时水印
直播过程中通过云导播台设置水印，可根据需要随时添加、修改和删除水印。
## 实时字幕
直播过程中通过云导播发送字幕，可根据需要随时发送，并实时显示。
## 画中画直播
主屏和小窗两路直播同时进行，以达到画中画直播活动的效果。
## 多分屏直播
一路直播流对应多个直播画面，目前支持三分屏直播和四分屏直播。



# 系统限制

## 日期与时间

日期与时间的表示有多种方式。为统一起见，除非是约定俗成或者有相应规范的，凡是HTTP标准中规定的表示日期和时间字段用GMT，其他日期时间表示的地方一律采用UTC时间，遵循ISO 8601，并做以下约束：
* 表示日期一律采用`YYYY-MM-DD`方式，例如`2014-06-01`表示2014年6月1日。
* 表示时间一律采用`hh:mm:ss`方式，并在最后加一个大写字母Z表示UTC时间。例如`23:00:10Z`表示UTC时间23点0分10秒。
* 凡涉及日期和时间合并表示时，在两者中间加大写字母T，例如`2014-06-01T23:00:10Z`表示UTC时间2014年6月1日23点0分10秒。

# 接口规范

## 请求头域

虎须云的API服务需要在请求的HTTP头域中包含以下信息：

* host（必填）
* x-hxy-date （必填）
* x-hxy-request-id（选填）
* authorization（必填）
* content-type（必填）
* content-length（选填）

作为示例，以下是一个标准的用户获取导播台LOGO时的请求头域内容:

```http
GET /lsp/api/v{version}/getLogo/{id} HTTP/1.1
accept-encoding: gzip, deflate
x-hxy-date: {utc-date-string}
host: api.lsp.huxuyun.com
accept: */*
connection: keep-alive
x-hxy-request-id: {hxy-request-id}
content-type: application/json
authorization: {hxy-authorization-string}
```

## 请求消息体格式(HTTP Request Body)

虎须云的API服务要求使用JSON格式的结构体来描述一个请求的具体内容。
作为示例，以下是一个标准的用户设置LOGO时的请求消息体格式：



```json 
{
    "enabled": true, //是否启用，true表示启用
    "url": "http://img.huxuyun.com/logo.png", //LOGO路径，LOGO可选择存储到百度云的BOS服务
    "width": 100.0, //宽
    "height": 100.0,//高
    "x": 10.0,  //横坐标
    "y": 10.0   //纵坐标
}

```



## 请求返回格式(HTTP Response)

虎须云的API服务均采用JSON格式的消息体作为响应返回的格式。
作为示例，以下是一个标准的用户设置LOGO时完整的请求返回：

```http
HTTP/1.1 200 OK
x-hxy-request-id: 8776558c-81d9-4f97-8e2c-f977a286095d
Date: Fri, 03 Jul 2015 09:28:13 GMT
Transfer-Encoding: chunked
Content-Type: application/json;charset=UTF-8
Cache-Control: no-cache

{
    "id":8795,
    "enabled": true, //是否启用，true表示启用
    "url": "http://img.huxuyun.com/logo.png", //LOGO路径，LOGO可选择存储到百度云的BOS服务
    "width": 100.0, //宽
    "height": 100.0,//高
    "x": 10.0,  //横坐标
    "y": 10.0   //纵坐标
}

```

## 错误信息格式

错误码 | 错误信息 | 描述 | HTTP状态码
---|---|---|---
AccessDenied | You have no permission to the live streaming processor | 不可以使用LSP，请联系工单开通 | 403
UserOverdue | your account is overdue, please renew it | 用户账号欠费，请续费 | 403



# LOGO接口(LOGO API)

## 设置LOGO

###请求语法
```http
POST /lsp/api/v1/setLogo HTTP/1.1
accept-encoding: gzip, deflate
x-hxy-date: 2016-07-18T02:21:45Z
host: api.lsp.huxuyun.com
accept: */*
user-agent: python-requests/2.4.0 CPython/2.7.12 Darwin/15.5.0
connection: keep-alive
x-hxy-request-id: a16f81a3-a968-4445-90c5-908b00361176
content-type: application/json
authorization: hxy-auth-v1/6107180b80ae42c0a821a5fe53ba615e/2016-07-18T02:21:45Z/1800/content-type;host;x-hxy-date/05665a7034200023b8554c1bac7ba7c0bc867301af54789a9448f6442bc5c7ad

# 设置并启用
{
    "enabled": true, ### 是否启用，true表示启用 ###
    "url": "http://img.huxuyun.com/logo.png", ###LOGO路径，LOGO可选择存储到百度云的BOS服务###
    "width": 100.0, /*宽*/
    "height": 100.0,/*高*/
    "x": 10.0,  /*横坐标*/
    "y": 10.0   /*纵坐标*/
}

# 设置但不启用
{
    "enabled": false, /*是否启用，true表示启用*/
    "url": "http://img.huxuyun.com/logo.png", /*LOGO路径，LOGO可选择存储到百度云的BOS服务*/
    "width": 100.0, /*宽*/
    "height": 100.0,/*高*/
    "x": 10.0,  /*横坐标*/
    "y": 10.0   /*纵坐标*/
}

```
LOGO图片建议使用透明png图片，推荐尺寸在200*200以内。

###响应内容
```http
HTTP/1.1 200 OK
Transfer-Encoding: chunked
x-hxy-request-id: a6b4d9b4-b803-4ace-96ce-907d3af5e642
Cache-Control: no-cache
X-Application-Context: application:8080
Date: Mon, 18 Jul 2016 01:41:58 GMT
Content-Type: application/json;charset=UTF-8

{
    "id": 8795,
    "enabled": false, /** 是否启用，true表示启用 */
    "url": "http://img.huxuyun.com/logo.png", /*LOGO路径，LOGO可选择存储到百度云的BOS服务*/
    "width": 100.0, /* 宽 */
    "height": 100.0,/* 高 */
    "x": 10.0,  /* 横坐标 */
    "y": 10.0   /* 纵坐标 */
}

```

## 查询LOGO

###请求语法
```http
POST /lsp/api/v1/getLogo/{id} HTTP/1.1
accept-encoding: gzip, deflate
x-hxy-date: 2016-07-18T02:21:45Z
host: api.lsp.huxuyun.com
accept: */*
user-agent: python-requests/2.4.0 CPython/2.7.12 Darwin/15.5.0
connection: keep-alive
x-hxy-request-id: a16f81a3-a968-4445-90c5-908b00361176
content-type: application/json
authorization: hxy-auth-v1/6107180b80ae42c0a821a5fe53ba615e/2016-07-18T02:21:45Z/1800/content-type;host;x-hxy-date/05665a7034200023b8554c1bac7ba7c0bc867301af54789a9448f6442bc5c7ad

```
 

###响应内容
```http
HTTP/1.1 200 OK
Transfer-Encoding: chunked
x-hxy-request-id: a6b4d9b4-b803-4ace-96ce-907d3af5e642
Cache-Control: no-cache
X-Application-Context: application:8080
Date: Mon, 18 Jul 2016 01:41:58 GMT
Content-Type: application/json;charset=UTF-8

{
    "id": 8795
    "enabled": false, /*是否启用，true表示启用*/
    "url": "http://img.huxuyun.com/logo.png", /*LOGO路径，LOGO可选择存储到百度云的BOS服务*/
    "width": 100.0, /*宽*/
    "height": 100.0,/*高*/
    "x": 10.0,  /*横坐标*/
    "y": 10.0   /*纵坐标*/
}

```

## LOGO列表

###请求语法

```http
GET /lsp/api/v1/getLogo HTTP/1.1
accept-encoding: gzip, deflate
x-hxy-date: 2016-07-18T01:41:56Z
host: api.lsp.huxuyun.com
accept: */*
user-agent: python-requests/2.4.0 CPython/2.7.12 Darwin/15.5.0
connection: keep-alive
x-hxy-request-id: a6b4d9b4-b803-4ace-96ce-907d3af5e642
content-type: application/json
authorization: hxy-auth-v1/6107180b80ae42c0a821a5fe53ba615e/2016-07-18T01:41:56Z/1800/content-type;host;x-hxy-date/67fdd6066f166f2420064b1f49388e93e0547b543a7847c967518c4f26a5a89b
```

###响应内容
```http
HTTP/1.1 200 OK
Transfer-Encoding: chunked
x-hxy-request-id: a6b4d9b4-b803-4ace-96ce-907d3af5e642
Cache-Control: no-cache
X-Application-Context: application:8080
Date: Mon, 18 Jul 2016 01:41:58 GMT
Content-Type: application/json;charset=UTF-8

{
    "logos":[
       {
         "id": 8795,
         "enabled": true, >     是否启用，true表示启用
         "url": "http://img.huxuyun.com/logo.png", >   LOGO路径，LOGO可选择存储到百度云的BOS服务
         "width": 100.0, /*宽*/
         "height": 100.0,/*高*/
         "x": 10.0,  /*横坐标*/
         "y": 10.0   /*纵坐标*/
      },
       {
         "id": 8796,
         "enabled": false, /*是否启用，true表示启用*/
         "url": "http://img.huxuyun.com/logo.png", /*LOGO路径，LOGO可选择存储到百度云的BOS服务*/
         "width": 100.0, /*宽*/
         "height": 100.0,/*高*/
         "x": 10.0,  /*横坐标*/
         "y": 10.0   /*纵坐标*/
      }
    ]
}
```


## 删除LOGO
/lsp/api/v1/deleteLogo/{id}
###请求语法
```http
DELETE /lsp/api/v1/deleteLogo/8795 HTTP/1.1
content-length: 0
accept-encoding: gzip, deflate
x-hxy-date: 2016-07-18T02:02:36Z
connection: keep-alive
accept: */*
user-agent: python-requests/2.4.0 CPython/2.7.12 Darwin/15.5.0
host: api.lsp.huxuyun.com
x-hxy-request-id: 486e24a0-8ef2-4c3e-9bb1-12d3da957d6e
content-type: application/json
authorization: hxy-auth-v1/6107180b80ae42c0a821a5fe53ba615e/2016-07-18T02:02:36Z/1800/content-type;host;x-hxy-date/f5262841314e1ab36d90d48b061b1e4086aac7c9f510dbdaea319f8bade4966f
```
###响应内容
```http
HTTP/1.1 200 OK
Transfer-Encoding: chunked
x-hxy-request-id: 486e24a0-8ef2-4c3e-9bb1-12d3da957d6e
Cache-Control: no-cache
Content-Disposition: inline;filename=f.txt
X-Application-Context: application:8080
Date: Mon, 18 Jul 2016 02:02:38 GMT
Content-Type: application/json;charset=UTF-8
```




# 输出接口(Output Stream API)
云导播台处理后的直播流，将转推到该输出接口的RTMP推流地址，观众可在输出接口的播放地址拉流观看。<br/>

支持用户提供推流地址和播放地址，或LSP分配的推流和播放地址。


## 设置输出


## 查询输出


## 更新输出




