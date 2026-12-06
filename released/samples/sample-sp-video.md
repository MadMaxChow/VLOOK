---
title: 对项目信息分类整理的看板
---



# 流媒体平台

## B站视频

*==内嵌 B 站视频（横屏）==*

<iframe loading="lazy" src="//player.bilibili.com/player.html?isOutside=true&aid=113423643837219&bvid=BV1miDpY5ERh&cid=26611613913&p=1&autoplay=0" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true"></iframe>

> ###### 如何获取 B 站视频的「嵌入代码」？
>
> ![获取B站视频嵌入代码](pic/bili-share-iframe.png#400w)
>
> （ 如发现导出 HTML 后无法播放，请检查嵌入代码中的 src 内容是否没有 `https:` 前缀，添加后再进行尝试 ）

> ###### 建议设置为不启用自动播放
>
> 由于B站视频默认是自动播放的，如果希望调整，可以在添加「嵌入代码」中 `src` 字段末尾添加 `autoplay=0` ，示例如下：
>
> *==添加「不自动播放」标识的示例==*
>
> ```html
> <iframe src="https://player.bilibili.com/player.html?bvid=BV1zhaiegE73&page=1&autoplay=0" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true"> </iframe>
> ```

> ###### 本地打开导出后的 HTML 里面的 B 站视频无法播放？
>
> 因为 B 站官网提供的「嵌入代码」中的视频链接 `src` 里没有 `https:` 前缀，这种情况下手工方式添加即可

## 抖音视频

*==内嵌抖音视频（竖屏）==*

<iframe loading="lazy" src="https://open.douyin.com/player/video?vid=7122698345268743431#pt" scrolling="no" border="0" frameborder="0" framespacing="0" allowfullscreen="true"></iframe>

> ###### 如何获取抖音视频的「嵌入代码」？
>
> 由于抖音官方没有提供像B站的「嵌入代码」的分享方式，但可以以B站嵌入代码为模板，将里面的 `src` 替换为抖音视频流播放链接即可。
>
> 抖音视频流播放链接中通过 `vid` 指定具体的视频标识，该标识可通过电脑的浏览器通过[抖音首页](https://www.douyin.com/discover)搜索打开视频后，从地址栏复制 `modal_id=` 后的内容。示例如下：
>
> *==浏览器打开抖音视频后地址栏内容==*
>
> ```http
> https://www.douyin.com/discover?modal_id=7365002781440085275
> ```
>
> *==抖音视频「嵌入代码」示例模板==*
>
> ```html
> <iframe src="https://open.douyin.com/player/video?vid=7122698345268743431#portrait" scrolling="no" border="0" frameborder="0" framespacing="0" allowfullscreen="true"></iframe>
> ```

> [!TIP]
>
> 对所有流媒体平台的视频默认都以「**横屏**」进行显示，如希望以「**竖屏**」显示，只需要在视频嵌入代码中 `src` 内容末尾添加 `#pt` 即可～

## 腾讯视频

*==内嵌腾讯视频==*

<iframe loading="lazy" frameborder="0" src="https://v.qq.com/txp/iframe/player.html?vid=w3533fllb37" allowFullScreen="true"></iframe>

> ###### 如何获取腾讯视频的「嵌入代码」？
>
> ![获取腾讯视频嵌入代码](pic/vqq-share-iframe.png#400w)

