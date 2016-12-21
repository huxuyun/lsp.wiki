4.返回商用申请页面，根据您的实际情况填写业务信息。

5.提交申请。我们将尽快审核您的信息，与您联系。

# 域名管理

“域名”是LSS 3.0特有的核心概念，分为推流域名和播放域名，分别CNAME至LSS所生成的地址。用户往推流域名上推流, 即可在播放域名上进行播放。一个域名（Domain）下可创建多个应用（App），一个应用（App）下可创建多个流（Stream）,每个应用（App）继承所属域名（Domain）的所有配置，同理，每个流（Stream）继承所属应用（App）的所有配置。

在域名管理页面，您可以进行域名创建、基本信息更新、输入输出设置及高级设置（转码、录制、水印、缩略图、安全策略）等一系列域名管理工作。

## 新建域名

1.  从侧边栏“域名管理”进入域名管理页面，点击“新建域名”，进行相关配置：

	**[直播推流](ProductDescription#直播推流)**

	选择资源所处的媒体中心，RTMP推流类型，填写推流/播放域名后点击“下一步”进入高级配置。

    ![](https://doc.bce.baidu.com/bce-documentation/LSS/LSS3_GettingStarted_V3_DomainManagement_CreatingDomain.PNG?responseContentDisposition=attachment)

	**[直播拉流](ProductDescription#直播拉流)**

	选择资源所处的媒体中心，RTMP或HTTP-FLV拉流类型，填写源站地址和播放域名后点击“下一步”进入高级配置。

    ![](https://doc.bce.baidu.com/bce-documentation/LSS/LSS3_GettingStarted_V3_DomainManagement_CreatingDomain_pull.PNG?responseContentDisposition=attachment)

2. 在高级配置环节，配置实时转码、同步录制、水印、缩略图、安全策略、通知等高级功能。配置完成后，点击“下一步”完成域名创建。

    * **实时转码：**LSS支持视音频实时转码处理，您可以通过转码模板选择适合自己编码标准、分辨率、码率、输出流类型和多码率等流处理参数。
    
        可通过“添加线路”配置多个转码模板实现多码率输出，最多可同时配置5路输出。
    
        ![](https://doc.bce.baidu.com/bce-documentation/LSS/LSS3_GettingStarted_V3_DomainManagement_ConfiguringDomain.PNG?responseContentDisposition=attachment) 

    * **同步录制：**LSS支持直播过程中同步录制，同时支持录制到BOS和录制到VOD，方便您随时重温精彩的直播内容。
    * **水印：**LSS支持为直播视频添加图片或时间戳水印，以满足您品牌推广、版权保护等需求。
    * **缩略图：**LSS支持在直播过程中实时截取一幀或多幀生成缩略图，以满足您视频预览、特殊幀提取、内容审核及制作直播间封面等需求。
    * **安全策略：**LSS提供推流认证、播放认证(即将开放)、内容加密（即将开放）、防盗链（即将开放）等安全机制，为您的视频资源提供全方位保护。
    * **通知：**输入通知名称和接口地址，直播状态转换时，系统会主动向您服务器推送消息。
    
           ![](https://doc.bce.baidu.com/bce-documentation/LSS/LSS3_GettingStarted_V3_DomainManagement_Notification.PNG?responseContentDisposition=attachment) 

3. 创建完成后，系统自动跳转至域名列表页面，您可以在此对域名进行管理操作：

   * **查看流：**一览域名下的所有流的详细信息。
   * **管理：**基本信息更新、输入输出设置及高级设置（转码、录制、水印、缩略图、安全策略)。
   
        进入域名详情页即可看到，用户指定的推流域名和播放域名分别CNAME至LSS生成“推流CNAME”和“播放CNAME”。

   * **关闭/开启：**关闭、开启间切换域名状态。
   * **删除：**域名关闭后可进一步删除。对于关闭状态的域名，域名列表的操作栏及域名详情页均会增加“删除”按钮以方便您的操作。删除操作不可逆，请您谨慎操作。

>**注意：**
>
>域名创建成功后，用户指定的推流域名和播放域名分别CNAME至LSS生成“推流CNAME”和“播放CNAME”，点击域名进入域名详情页即可获取。
>
>对“推流CNAME”和“播放CNAME”进行域名解析后即可进行推流和播放。您可以使用任意云厂商的域名解析服务，推荐您使用百度云[网站服务->域名服务](https://cloud.baidu.com/product/bcd.html)，具体请参见[配置CNAME](#配置CNAME)。

## 设置https 

用户选择FLV 或 HLS 格式作为输出时，会发起 HTTPS 请求，LSS 将使用用户上传的 SSL 证书去校验https 请求的合法性并返回内容。实现流程如下图：

！[](https://doc.bce.baidu.com/bce-documentation/LSS/lss-https.png)

**前提条件**

配置 HTTPS 的播放域名，需要上传证书，了解证书详情请参考[证书管理](../Reference/CertificationManagement#简介)。

**操作步骤**

1. 登录管理控制台，进入“音视频直播LSS”操作界面。
2. 进入包含 FLV或 HLS 播放域名的详情页，在HLS 输出和FLV 输出页签添加 HTTPS 证书。
3. 点击编辑按键，在弹框中选择您的https证书。如还未创建证书，参考[证书管理](../Reference/CertificationManagement#简介)。
！[](https://doc.bce.baidu.com/bce-documentation/LSS/lss-httpscertificated.png)
4. 点击“确认”，完成设置HTTPS。

## 配置CNAME

CNAME即指别名记录，通过配置CNAME，您可将域名指向另一个域名，再由另一个域名提供IP。

当您使用百度云LSS 3.0完成域名创建后，您指定的推流域名和播放域名分别CNAME至LSS生成的“推流CNAME”和“播放CNAME”，点击域名进入域名详情页即可获取。对“推流CNAME”和“播放CNAME”进行域名解析后即可进行推流和播放。这里以百度云[网站服务->域名服务](https://cloud.baidu.com/product/bcd.html)为例，介绍如何配置CNAME。

1. 登录百度云官网并从“产品服务-->域名服务”进入域名服务管理控制台。
2. 点击侧边栏“域名管理”进入域名管理页面，在域名管理列表中定位目标域名。
3. 点击操作栏下的“解析”按钮对推流/播放CNAME添加CNAME类型的解析。

     * 记录类型：CNAME
     * 主机记录：子域名
     * 线路类型：默认
     * 记录值：百度云LSS服务提供的CNAME值
     
           ![](https://doc.bce.baidu.com/bce-documentation/LSS/LSS3_GettingStarted_V3_DomainManagement_ConfiguringCNAME.PNG?responseContentDisposition=attachment) 

>**注意：**如果您在其他云厂商购买的域名，建议您通过[域名转入](../BCD/GettingStarted#域名转入)将域名转至百度云，再配置CNAME。您也可以直接在域名服务商那里配置CNAME。
   
# 流管理

流（Stream）是最基本的直播管理单元。一个域名（Domain）下可创建多个应用（App），一个应用（App）下可创建多个流（Stream）,每个应用（App）继承所属域名（Domain）的所有配置，同理，每个流（Stream）继承所属应用（App）的所有配置。

1. 从侧边栏“流管理”进入流管理页面，点击“新建流”，填写应用名称（App Name）和流名称（Stream Name）并选择所属域名和直播源协议（目前仅支持“RTMP推流”）后点击“确定”。

    ![](https://doc.bce.baidu.com/bce-documentation/LSS/LSS3_GettingStarted_V3_DomainManagement_CreatingStream.PNG?responseContentDisposition=attachment) 

2. 创建完成后，系统自动跳转至流列表页面，您可以点击流名称查看详情，包括基本信息、输入输出设置（直播源协议、推流地址）及高级设置（转码、录制、水印、缩略图、安全策略)。

    进入Stream详情页即可看到，用户输入的推流/播放域名及应用/流名称拼接形成推流地址和播放地址。
    
    例如，用户的输入如下：

    * 推流域名：`<push.your-domain.com>`
    * 播放域名：`<play.your-domain.com>`，
    * 应用名称：`<your-app>`
    * 流名称：`<your-stream>`
    
    根据拼接规则可得到：
    * 推流地址：`rtmp://<push.your-domain.com>/<your-app>/<your-stream>`
    
    播放地址分FLV、RTMP和HLS:

    * FLV播放地址
    
        - L0线路： `http://<play.your-domain.com>/<your-app>/<your-stream>.flv`
        - L1线路： `http://<play.your-domain.com>/<your-app>/<your-stream>-L1.flv`
        - L2线路： `http://<play.your-domain.com>/<your-app>/<your-stream>-L2.flv`
        - L3线路： `http://<play.your-domain.com>/<your-app>/<your-stream>-L3.flv`
        - L4线路： `http://<play.your-domain.com>/<your-app>/<your-stream>-L4.flv`
        
    * RTMP播放地址
    
        - L0线路： `rtmp://<play.your-domain.com>/<your-app>/<your-stream>`
        - L1线路： `rtmp://<play.your-domain.com>/<your-app>/<your-stream>-L1`
        - L2线路： `rtmp://<play.your-domain.com>/<your-app>/<your-stream>-L2`
        - L3线路： `rtmp://<play.your-domain.com>/<your-app>/<your-stream>-L3`
        - L4线路： `rtmp://<play.your-domain.com>/<your-app>/<your-stream>-L4`     

    * HLS播放地址
    
        - L0线路： `http://<play.your-domain.com>/<your-app>/<your-stream>.m3u8`
        - L1线路： `http://<play.your-domain.com>/<your-app>/<your-stream>-L1.m3u8`
        - L2线路： `http://<play.your-domain.com>/<your-app>/<your-stream>-L2.m3u8`
        - L3线路： `http://<play.your-domain.com>/<your-app>/<your-stream>-L3.m3u8`
        - L4线路： `http://<play.your-domain.com>/<your-app>/<your-stream>-L4.m3u8`
    
       用户模板创建完成后，您可以在[创建域名](#域名管理)的高级配置环节开启“实时转码”，通过“添加线路”配置多个转码模板（系统模板或用户模板）实现多码率输出，最多可同时配置5路输出。

# 模板管理

直播模板用于对音视频直播进行参数配置，LSS提供转码、录制、水印、缩略图四种类型的直播模板。

## 转码模板

转码模板可以配置音视频编码标准、码率、输出流类型等基本参数，包括两类：

* 样例模板：系统内置，方便您直接使用从而简化域名配置。
* 用户模板：自定义模板，根据需求量身定制从而更好地适配用户业务场景。


1.从侧边栏“模板管理->转码”进入转码模板管理页面，点击“新建用户模板”进入模板创建页面后，可基于样例模板或空模版创建用户模板。

目前LSS提供下述样例模板：

<table border="1" class="docutils">

<thead valign="bottom">
<tr class="row-odd"><th class="head">preset</th>
<th class="head">description</th>
</tr>
</thead>
<tbody align="left">
<td>lss.forward_only</td>
<td align="left">RTMP输出，只做转发，保持输入分辨率与码率不变</td>
<tr class="row-even">
<tr class="row-even">
<td>lss.lss_1280x720</td>
<td align="left">高清720p，16:9，RTMP输出</td>
</tr>
<td>lss.lss_960x720</td>
<td align="left">高清720p，4:3，RTMP输出</td>
</tr>
<tr class="row-even">
<td>lss.lss_854x480</td>
<td align="left">标清480p，16:9，RTMP输出</td>
</tr>
<tr class="row-even">
<td>lss.lss_640x480</td>
<td align="left">标清480p，4:3，RTMP输出</td>
</tr>
<tr class="row-even">
<td>lss.lss_480x360</td>
<td align="left">标清360p，4:3，RTMP输出</td>
</tr>
<tr class="row-even">
<td>lss.lss_320x240</td>
<td align="left">低清240p，4:3，RTMP输出</td>
</tr>
</tbody>
</table>

2.填写模板基本信息和配置项后点击“完成并创建”。

参数详情：
            
<table border="1" class="docutils">
<colgroup>
<col width="15%" />
<col width="25%" />
<col width="25%" />
<col width="25%" />
<col width="10%" />
</colgroup>
<thead valign="bottom">
<th class="head">分类</th>
<th class="head">参数名称</th>
<th class="head">描述</th>
<th class="head">可选值</th>
<th class="head">必要性</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-odd"><td rowspan=6>基本信息</td>
</tr>
<tr>
<td>样例模板</td>
<td>为用户提供参考模板，包括内置转码模板和空模版。</td>
<td>内置转码模板、已创建的用户模板、空模版</td>
<td>必填</td>
</tr>
<tr>
<td>模板名称</td>
<td>命名自定义模板，命名规则见控制台，用户命名空间内唯一</td>
<td>-</td>
<td>必填</td>
</tr>
<tr class="row-odd">
<td>模板描述</td>
<td>自定义模版的类型描述，包括清晰度、分辨率等</td>
<td>-</td>
<td>可选</td>
</tr>
<tr class="row-odd">
<td>直播类型</td>
<td>包括两种类型的转码模板，仅用于转发的模板和实时转码的模板</td>
<td>仅转发、实时转码</td>
<td>必填</td>
</tr>
</tbody>
</table>

转码模板的高级配置项参见下表，其中视频和音频项至少配置一种。

<table border="1" class="docutils">
<colgroup>
<col width="15%" />
<col width="25%" />
<col width="25%" />
<col width="25%" />
<col width="10%" />
</colgroup>
<thead valign="bottom">
<th class="head">分类</th>
<th class="head">参数名称</th>
<th class="head">描述</th>
<th class="head">可选值</th>
<th class="head">必要性</th>
</tr>
</thead>
<tr class="row-odd"><td rowspan=8>视频</td>
</tr>
<tr class="row-odd"><td>编码标准</td>
<td>视频编解码</td>
<td>h264</td>
<td>可选</td>
</tr>
<tr class="row-even"><td>编码规格</td>
<td>指定目标视频所用编码规格</td>
<td>baseline, main, high</td>
<td>可选</td>
</tr>
<tr class="row-odd"><td>码率</td>
<td>视频目标码率（单位 bps）</td>
<td>-</td>
<td>可选</td>
</tr>
<tr class="row-even"><td>最大帧率</td>
<td>目标视频最大帧率</td>
<td>10, 15, 20, 
23.97, 24, 25,
29.97, 30, 50, 
60</td>
<td>可选</td>
</tr>
<tr class="row-odd"><td>最大宽度</td>
<td>目标视频的最大宽度</td>
<td>128 ~ 4096，必须为2的倍数</td>
<td>可选</td>
</tr>
<tr class="row-odd"><td>最大高度</td>
<td>目标视频的最大高度</td> 
<td>96 ~ 3072，必须为2的倍数</td>
<td>可选</td>
</tr>
<tr class="row-odd"><td>尺寸伸缩策略</td>
<td>视频图像的尺寸伸缩策略</td>
<td>keep，保持原始视频尺寸（默认值）；
shrinkToFit，原始视频尺寸自适应；
stretch，表示拉伸原始视频尺寸。</td>
<td>可选</td>
</tr>
<tr class="row-odd"><td rowspan=5>音频</td>
</tr>
<tr class="row-odd"><td>编码标准</td>
<td>音频编码方式</td>
<td>目前音频编码标准只支持AAC</td>
<td>可选</td>
</tr>
<tr class="row-odd"><td>采样率</td>
<td>音频采样率</td>
<td>22050, 32000, 44100, 
48000, 96000，(auto)与输入保持一致</td>
<td>可选</td>
</tr>
<tr class="row-odd"><td>码率</td>
<td>音频目标码率</td>
<td>大于等于1000</td>
<td>可选</td>
</tr>
<tr class="row-odd"><td>声道</td>
<td>音频声道数目</td>
<td>单声道、双声道、与输入一致</td>
<td>可选</td>
</tr>
</tbody>
</table>
 
## 录制模板

LSS提供直播视频录制功能，通过在创建录制模板时指定视频存储路径，并在域名配置中绑定适当的录制模板，即可将直播内容同步录制到[对象存储BOS](https://cloud.baidu.com/product/bos.html)或[音视频点播VOD](https://cloud.baidu.com/product/vod.html)。

录制策略如下：

* 主播端连接不断开且网络稳定，则录制为一个视频文件。
* 主播端断开，或者网络不稳定均有可能导致录制多个视频文件，具体策略如下： 

    - 主播端断开，每断开一次就录制一个视频文件；
    - 主播端网络不稳定，无流时长在30秒内不会触发新的录制操作，超过30秒才会重新录制一个视频文件。

从侧边栏“模板管理->录制”进入录制模板管理页面，点击“新建录制模板”进入模板创建页面，填写模板基本信息和配置项后点击“完成并创建”。

<table border="1" class="docutils">
<colgroup>
<col width="25%" />
<col width="60%" />
<col width="15%" />
</colgroup>
<thead valign="bottom">
<th class="head">参数名称</th>
<th class="head">描述</th>
<th class="head">必要性</th>
</tr>
</thead>
<tr class="row-odd"><td>模板名称</td>
<td>录制模板的名称</td>
<td>必填</td>
</tr>
<tr class="row-even"><td>模板描述</td>
<td>当前模板的相关信息</td>
<td>可选</td>
</tr>
<tr class="row-odd"><td>存储模式</td>
<td>同步录制到对象存储BOS或音视频点播VOD</td>
<td>必选</td>
</tr>
<tr class="row-even"><td>录制模式</td>
<td>与输出流一致</td>
<td>必选</td>
</tr>
<tr class="row-odd"><td>所属地域</td>
<td>北京、广州</td>
<td>必选</td>
</tr>
<tr class="row-odd"><td>选择BOS Bucket</td>
<td>选择录制文件保存的BOS Bucket路径</td>
<td>必选</td>
</tr>
<tr class="row-odd"><td>录制视频格式</td>
<td>MP4、M3U8</td>
<td>必选</td>
</tr>
<tr class="row-odd"><td>单个录制文件时长</td>
<td>设置录制的视频文件时长，输入1~360分钟</td>
<td>必选</td>
</tr>
<tr class="row-odd"><td>录制文件命名模式</td>
<td>系统默认pattern=%d%a/%s/recording_%t.%f；<br/>
其中，%d: domain<br/>%a: App名称<br/>%s: stream名称<br/>%t: 录制开始时间，CST时区，精确到秒<br/>%T: 录制结束时间，CST时区，精确到秒<br/>%f: 录制文件格式<br/>例如，生成的录制文件名形如'domain/appName/streamName/recording_20160213120931.mp4'</td>
<td>可选</td>
</tr>
</tbody>
</table>

**说明：**

* 使用BOS Bucket存储时，用户需要对录制模板中使用的Bucket授予LSS服务账号WRITE权限（目前在用户创建录制模板时，LSS服务会自动添加该授权）。
* 请不要删除录制文件的Bucket和WRITE权限，否则在直播过程中无法正常录制视频流。

![](https://doc.bce.baidu.com/bce-documentation/LSS/lss-bucketset.png?responseContentDisposition=attachment)

## 水印模板

在直播会话中，可以通过水印模板（支持图片水印和时间戳水印）对输出视频添加水印，水印模版中定义水印的详细参数集合用于完成水印添加，包括水印形态（图片、时间戳）、水印大小、位置等。

从侧边栏“模板管理->水印”进入水印模板管理页面，点击“新建水印模板”进入模板创建页面，填写模板基本信息和配置项后点击“完成并创建”。

* 图片水印

| 参数 | 描述 | 是否必须 | 
| :---- | :---- | :---- |
|模板名称|字符串，可由小写字母、数字、下划线组成，必须以小写字母开头，最长40个字符|是|
|类型|图片水印|是| 
|图片|支持PNG、JPG、GIF三种图片格式，推荐使用PNG和GIF透明背景的图标。有效值：大小<200kb，尺寸< 200*200像素|是|
|最大宽度|有效值：[10-4096]间的偶数。不设置时，如果设置了最大高度则会根据原始图片宽高比计算水印宽度，否则和原始图片宽度保持一致|否|
|最大高度|有效值：[10-3072]间的偶数。不设置时，如果设置了最大宽度则会根据原始图片宽高比计算水印高度，否则和原始图片高度保持一致|否|
|伸缩策略|目前仅支持：keep（与原图片宽高比例一致）|否|
|显示位置|九宫格形式，分左上、中上、右上、左中、居中、右中、左下、中下、右下|否|
|水平偏移|`显示位置`有水平偏移时有效。单位：像素，有效值：[0-4096]，默认值：10|否|
|垂直偏移|`显示位置`有垂直偏移时有效。单位：像素，有效值：[0-3072]，默认值：10|否|

* 时间戳水印

| 参数 | 描述 | 是否必须 | 
| :---- | :---- | :---- |
|模板名称|字符串，可由小写字母、数字、下划线组成，必须以小写字母开头，最长40个字符|是|
|类型|时间戳水印|是| 
|时区|支持`CST（中国标准时间）`、`UTC（世界统一时间）`两种类型|是|
|透明度|有效值：[0-100]%，0表示完全透明，100%表示完全不透明|否|
|文字样式|设置字体、大小、颜色。字体目前仅支持`Arial`；大小有效值：[1-72]，默认值：16；颜色默认值：白色|否|
|颜色背景| 默认值：无|否|
|显示位置|九宫格形式，分左上、中上、右上、左中、居中、右中、左下、中下、右下|否|
|水平偏移|`显示位置`有水平偏移时有效。单位：像素，有效值：[0-4096]，默认值：10|否|
|垂直偏移|`显示位置`有垂直偏移时有效。单位：像素，有效值：[0-3072]，默认值：10|否|

## 缩略图模板

在直播会话中，可以通过缩略图模板为输出视频生成缩略图，缩略图模版中定义缩略图的详细参数集合用，包括图片格式、伸缩策略及尺寸大小、[BOS Bucket](../BOS/GettingStarted#管理Bucket)及所属区域等。

从侧边栏“模板管理->缩略图”进入缩略图模板管理页面，点击“新建缩略图模板”进入模板创建页面，填写模板基本信息和配置项后点击“完成并创建”。

| 参数 | 描述 | 是否必须 | 
| :---- | :---- | :---- |
|模板名称|字符串，可由小写字母、数字、下划线组成，必须以小写字母开头，最长40个字符|是|
|模板描述|模板说明信息|否|
|图片格式|目前仅支持jpg|是|
|尺寸伸缩策略|目前仅支持(Strech)拉伸原视频尺寸|是|
|所属地域|支持北京、广州两个区域，默认值：北京|是|
|选择BOS Bucket|指定目标[BOS Bucket](../BOS/GettingStarted#管理Bucket)后，系统会授权LSS服务访问此Bucket|是|
|缩略图宽度|[10-4096]间的偶数，输入值超过视频实际宽度时按输入值输出|否|
|缩略图高度|[10-3072]间的偶数，输入值超过视频实际高度时按输入值输出|否|
|截图间隔|[1-21600]，单位：秒|否|
|文件命名模式|系统默认pattern=%d%a/%s/thumbnails/%t.%f；<br/>其中，%d：domain<br/>%a: App名称</br>%s: Stream流名称<br/>%t: 缩略图截图时间，CST时区，精确到秒<br/>%f: 缩略图文件格式<br/>例如，生成的缩略图文件名形如'domain/appName/streamName/thumbnails/20160213120931.jpg'|否|

# 安全策略

安全策略是用于配置直播会话安全机制的一组策略，包括在直播过程中使用的推流认证、播放认证（即将开放）、内容加密（即将开放）、防盗链（即将开放）三种安全保障机制。

当前系统默认不开启安全策略，需要您手动开启安全策略。

## 流认证

**推流认证：**为确保推流地址不被非法占用，LSS提供token认证和有效期限相结合的推流地址。开启推流认证后，在会话详情页面中获取附带token的推流地址，且可以设置有效推流时长。

假设您对默认安全组进行了更新，同时打开了推流认证，并从控制台获取到值为`asdfghjkl`的key，对于推流地址`rtmp://<push.your-domain.com>/<your-app>/<your-stream>`，token计算方式及合法推流地址如下所示：

* token计算方式：

    `sha256_hex('rtmp://<push.your-domain.com>/<your-app>/<your-stream>;2016-10-10T00:00:00Z', 'asdfghjkl')`

    其中`2016-10-10T00:00:00Z`为token的超时时间，您可以根据需要进行设置。

* 合法推流地址：

    `rtmp://<push.your-domain.com>/<your-app>/<your-stream>?token={计算出来的token值}&expire=2016-10-10T00:00:00Z`

# 统计分析

LSS提供直播统计功能，包括直播域名、请求数、下行流量及下行带宽统计。

* 域名

    LSS服务会统计当前账户所有/特定域名的直播数据，包括直播总时长（推流时长）、累积播放时长（用户观看时长，不用用户累加计时）、并发连接数峰值、带宽峰值和总流量，点击特定域名可进一步查看域名下所有流的统计信息。您可以按照不同的时间跨度（全部、今天、近7天、近30天）筛选数据。

* 请求数
    
    您可以查看不同的时间跨度（全部、今天、近7天、近30天）内所有/特定域名的请求数，包括总请求数、RTMP请求数、HLS请求数、FLV请求数。

* 下行流量

    您可以查看不同的时间跨度（全部、今天、近7天、近30天）内所有/特定域名的下行流量情况。切换不同的时间跨度，流量统计的粒度也不同：

    - 今天或昨天：每5分钟统计1次所有用户观看直播的下行流量数据。另外，当前显示的统计数据，存在2~5分钟延时。
    - 近7天或近30天，统计每小时产生的下行流量。

* 下行带宽

    您可以查看不同的时间跨度（全部、今天、近7天、近30天）内所有/特定域名的下行带宽情况。与下行流量统计方法相同。
