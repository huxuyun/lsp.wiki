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


# 请求格式
LSP云导播台的API接口是临时性的，随着LSP实例的启动而开启，随着LSP实例的销毁而销毁，请求地址为：**http://instanceIp:6969/接口路径**。<br/>

对于GET和POST请求，请求的主体必须是JSON 格式，而且 HTTP Header 的 Content-Type 需要设置为 application/json。

# 实例接口

## 获取实例配置

###请求举例
```http
curl -X POST http://localhost:6969/lsp/api/v1/instance/get
```
以上请求是在本地启动LSP实例，生产环境中需将localhost换为实例ip。

###响应举例
```json
{
    "id":228,
    "out":{
        "id":223,
        "enabled":true,
        "customerRtmpPushUrl":null,
        "customerRtmpPlayUrl":null,
        "customerFlvPlayUrl":null,
        "customerHlsPlayUrl":null,
        "rtmpPlayUrl":"rtmp://play.huxuyun.com/live/2eb9c73b-483f-492b-9a88-052c556fd466",
        "flvPlayUrl":"http://play.huxuyun.com/live/ff6671f0-6b75-4148-85fa-967ed118b1a3.flv",
        "hlsPlayUrl":"http://play.huxuyun.com/live/ce19044e-d3c9-4f6f-9d6f-70378fd104bc.m3u8",
        "width":640,
        "height":360,
        "audioBitrate":800,
        "videoBitrate":48,
        "gopCache":3,
        "enabledCBR":false,
        "qmin":31,
        "qmax":1024,
        "enabledAudio":true,
        "enabledVideo":true,
        "delayed":false,
        "delay":0
    },
    "single":{
        "id":224,
        "enabled":true,
        "currentChannel":{
            "id":219,
            "rtmpPullUrl":null,
            "httpPullUrl":null,
            "rtmPushUrl":"rtmp://push.huxuyun.com/live/42b1a2e2-7bf6-47aa-99e9-b401f8e013f9",
            "enabledAudio":true,
            "enabledVideo":true
        }
    },
    "pip":{
        "id":225,
        "main":{
            "id":219,
            "rtmpPullUrl":null,
            "httpPullUrl":null,
            "rtmPushUrl":"rtmp://push.huxuyun.com/live/42b1a2e2-7bf6-47aa-99e9-b401f8e013f9",
            "enabledAudio":true,
            "enabledVideo":true
        },
        "child":{
            "id":220,
            "rtmpPullUrl":null,
            "httpPullUrl":null,
            "rtmPushUrl":"rtmp://push.huxuyun.com/live/9dc30a98-e31a-4cfe-b966-7d269b0cb48e",
            "enabledAudio":true,
            "enabledVideo":true
        },
        "enabled":false
    },
    "three":{
        "id":226,
        "first":{
            "id":219,
            "rtmpPullUrl":null,
            "httpPullUrl":null,
            "rtmPushUrl":"rtmp://push.huxuyun.com/live/42b1a2e2-7bf6-47aa-99e9-b401f8e013f9",
            "enabledAudio":true,
            "enabledVideo":true
        },
        "second":{
            "id":220,
            "rtmpPullUrl":null,
            "httpPullUrl":null,
            "rtmPushUrl":"rtmp://push.huxuyun.com/live/9dc30a98-e31a-4cfe-b966-7d269b0cb48e",
            "enabledAudio":true,
            "enabledVideo":true
        },
        "third":{
            "id":221,
            "rtmpPullUrl":null,
            "httpPullUrl":null,
            "rtmPushUrl":"rtmp://push.huxuyun.com/live/1039d76e-aacc-49b6-b9d3-bc7533acb1c9",
            "enabledAudio":true,
            "enabledVideo":true
        },
        "enabled":false
    },
    "four":{
        "id":227,
        "enabled":false,
        "first":{
            "id":219,
            "rtmpPullUrl":null,
            "httpPullUrl":null,
            "rtmPushUrl":"rtmp://push.huxuyun.com/live/42b1a2e2-7bf6-47aa-99e9-b401f8e013f9",
            "enabledAudio":true,
            "enabledVideo":true
        },
        "second":{
            "id":220,
            "rtmpPullUrl":null,
            "httpPullUrl":null,
            "rtmPushUrl":"rtmp://push.huxuyun.com/live/9dc30a98-e31a-4cfe-b966-7d269b0cb48e",
            "enabledAudio":true,
            "enabledVideo":true
        },
        "third":{
            "id":221,
            "rtmpPullUrl":null,
            "httpPullUrl":null,
            "rtmPushUrl":"rtmp://push.huxuyun.com/live/1039d76e-aacc-49b6-b9d3-bc7533acb1c9",
            "enabledAudio":true,
            "enabledVideo":true
        },
        "fourth":{
            "id":222,
            "rtmpPullUrl":null,
            "httpPullUrl":null,
            "rtmPushUrl":"rtmp://push.huxuyun.com/live/c0e01cbf-5db7-455f-9989-cc6617684f62",
            "enabledAudio":true,
            "enabledVideo":true
        }
    },
    "in0":{
        "id":219,
        "rtmpPullUrl":null,
        "httpPullUrl":null,
        "rtmPushUrl":"rtmp://push.huxuyun.com/live/42b1a2e2-7bf6-47aa-99e9-b401f8e013f9",
        "enabledAudio":true,
        "enabledVideo":true
    },
    "in1":{
        "id":220,
        "rtmpPullUrl":null,
        "httpPullUrl":null,
        "rtmPushUrl":"rtmp://push.huxuyun.com/live/9dc30a98-e31a-4cfe-b966-7d269b0cb48e",
        "enabledAudio":true,
        "enabledVideo":true
    },
    "in2":{
        "id":221,
        "rtmpPullUrl":null,
        "httpPullUrl":null,
        "rtmPushUrl":"rtmp://push.huxuyun.com/live/1039d76e-aacc-49b6-b9d3-bc7533acb1c9",
        "enabledAudio":true,
        "enabledVideo":true
    },
    "in3":{
        "id":222,
        "rtmpPullUrl":null,
        "httpPullUrl":null,
        "rtmPushUrl":"rtmp://push.huxuyun.com/live/c0e01cbf-5db7-455f-9989-cc6617684f62",
        "enabledAudio":true,
        "enabledVideo":true
    }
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
    "id":8795,
    "enabled": true, //是否启用，true表示启用
    "url": "http://img.huxuyun.com/logo.png", //LOGO路径，LOGO可选择存储到百度云的BOS服务
    "width": 100.0, //宽
    "height": 100.0,//高
    "x": 10.0,  //横坐标
    "y": 10.0   //纵坐标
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
    "logos": [
        {
          "id":8795,
          "enabled": true, //是否启用，true表示启用
           "url": "http://img.huxuyun.com/logo.png", //LOGO路径，LOGO可选择存储到百度云的BOS服务
          "width": 100.0, //宽
          "height": 100.0,//高
          "x": 10.0,  //横坐标
          "y": 10.0   //纵坐标
      },
      {
          "id":8796,
          "enabled": false, //是否启用，true表示启用
          "url": "http://img.huxuyun.com/logo2.png", //LOGO路径，LOGO可选择存储到百度云的BOS服务
          "width": 100.0, //宽
          "height": 100.0,//高
          "x": 10.0,  //横坐标
          "y": 10.0   //纵坐标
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




