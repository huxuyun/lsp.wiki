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
###响应参数
字段名称 | 字段类型 | 默认值 | 备注
---|---|---|---
out | OutputChannelInfo | 1080P、720和480P三种默认配置 | 云导播台LSP的最终输出流配置，详见输出设置部分
in0 | InputChannelInfo | 默认仅提供推流地址，拉流需用户配置拉流地址 | LSP目前支持四个直播源输入，支持推流和拉流，in0是第一个直播源，详见直播源设置部分
in1 | InputChannelInfo | 默认仅提供推流地址，拉流需用户配置拉流地址 | LSP目前支持四个直播源输入，支持推流和拉流，in1是第二个直播源，详见直播源设置部分
in2 | InputChannelInfo | 默认仅提供推流地址，拉流需用户配置拉流地址 | LSP目前支持四个直播源输入，支持推流和拉流，in2是第三个直播源，详见直播源设置部分
in3 | InputChannelInfo | 默认仅提供推流地址，拉流需用户配置拉流地址 | LSP目前支持四个直播源输入，支持推流和拉流，in3是第四个直播源，详见直播源设置部分
single | SingleModel | 默认使用in0作为输入 | LSP目前支持四中分屏模式，其中SingleModel指普通的单屏输出模式，详见单屏设置部分
pip | PipModel | 默认使用in0作为主画面，in1作为子画面 | LSP目前支持四中分屏模式，其中PipModel指画中画输出模式，详见画中画设置部分
three | ThreeSplitModel | 默认使用in0、in1、in2三个输入源 | LSP目前支持四中分屏模式，其中ThreeSplitModel指三分屏输出模式，详见三分屏设置部分
four | FourSplitModel | 默认使用in0、in1、in2、in3四个输入源 | LSP目前支持四中分屏模式，其中FourSplitModel指四分屏输出模式，详见四分屏设置部分

## 重置实例配置

###请求举例
```http
curl -X POST http://localhost:6969/lsp/api/v1/instance/reset
```
将实例重置为系统默认配置，调用时请务必慎重！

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






