# LOGO配置接口

通过云导播台LSP可实时添加、删除图片水印，支持多个图片水印。

## 获取LOGO配置

###请求举例
```http
//列出所有LOGO配置
curl -X POST http://localhost:6969/lsp/api/v1/logo/list

//列出指定LOGO配置
curl -X POST http://localhost:6969/lsp/api/v1/logo/get?id=1

```
以上请求是在本地启动LSP实例，生产环境中需将localhost换为实例ip。

###响应参数
字段名称 | 字段类型 | 默认值 | 备注
---|---|---|---
enabled | Boolean | true | 是否启用该LOGO，默认为true
url | String | 用户设置 | 用户设置的logo图片地址，推荐使用透明png图片，尺寸 < 200*200
width | Integer | 宽 | LOGO宽度
height | Integer | 高 | LOGO高度
x | Integer | 在视频中的横坐标 | LOGO水平位置
y | Integer | 在视频中的纵坐标 | LOGO垂直位置

###响应举例
```json
{
    "id":1,
    "enabled":false,
    "url":"http://lss-watermarks.bj.bcebos.com/wmk-geygv36hefi5hdy8.png",
    "width":100,
    "height":100,
    "x":1280,
    "y":780
}
```

## 新增LOGO

添加一下新LOGO。

###请求举例
```http
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "enabled":true,
    "url":"http://img.huxuyun.com/wmk-geygv36hefi5hdy8.png",
    "width":80,
    "height":80,
    "x":1080,
    "y":680
}' \
http://localhost:6969/lsp/api/v1/logo/add
```
注意：请求json中不能包含id。

###响应举例
```json
{
    "id":249,
    "enabled":true,
    "url":"http://img.huxuyun.com/wmk-geygv36hefi5hdy8.png",
    "width":80,
    "height":80,
    "x":1080,
    "y":680
}
```

## 启用LOGO

直播输出流中显示该LOGO。

###请求举例
```http
curl -X POST http://localhost:6969/lsp/api/v1/logo/enable?id=1
```

###响应举例
```json
{
    "id":1,
    "enabled":true,
    "url":"http://lss-watermarks.bj.bcebos.com/wmk-geygv36hefi5hdy8.png",
    "width":100,
    "height":100,
    "x":1280,
    "y":780
}

```

## 禁用LOGO

直播输出流中不显示该LOGO。

###请求举例
```http
curl -X POST http://localhost:6969/lsp/api/v1/logo/disable?id=1
```

###响应举例
```json
{
    "id":1,
    "enabled":false,
    "url":"http://lss-watermarks.bj.bcebos.com/wmk-geygv36hefi5hdy8.png",
    "width":100,
    "height":100,
    "x":1280,
    "y":780
}

```

## 删除LOGO

测底删除指定LOGO，删除后将不能找回。

###请求举例
```http
curl -X POST http://localhost:6969/lsp/api/v1/logo/delete?id=1
```

###响应举例
```json
{
    "code":200,
    "message":"success",
    "requestId":""
}

```


