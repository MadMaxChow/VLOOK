---
title: 对项目信息分类整理的看板
---



# Streaming Platforms

## Bilibili Videos

*==Embedded Bilibili Video (Landscape)==*

<iframe loading="lazy" src="//player.bilibili.com/player.html?isOutside=true&aid=113423643837219&bvid=BV1miDpY5ERh&cid=26611613913&p=1&autoplay=0" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true"></iframe>

> ###### How do I get the Bilibili video embed code?
>
> ![Get Bilibili Embed Code](pic/bili-share-iframe.png#400w)
>
> (If the video cannot be played after exporting to HTML, please check whether the `src` value in the embed code is missing the `https:` prefix. Add it manually and try again.)

> ###### It is recommended to disable autoplay
>
> Since Bilibili videos autoplay by default, you can disable this behavior by appending `autoplay=0` to the end of the `src` URL in the embed code, as shown below:
>
> *==Example of disabling autoplay==*
>
> ```html
> <iframe src="https://player.bilibili.com/player.html?bvid=BV1zhaiegE73&page=1&autoplay=0" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true"> </iframe>
> ```

> ###### Why can't embedded Bilibili videos be played when opening the exported HTML locally?
>
> This is because the video URL (`src`) in the embed code provided by the Bilibili website does not include the `https:` prefix. Simply add it manually.

## Douyin Videos

*==Embedded Douyin Video (Portrait)==*

<iframe loading="lazy" src="https://open.douyin.com/player/video?vid=7122698345268743431#pt" scrolling="no" border="0" frameborder="0" framespacing="0" allowfullscreen="true"></iframe>

> ###### How do I get the Douyin video embed code?
>
> Although Douyin does not officially provide an embed code like Bilibili, you can use the Bilibili embed code as a template and simply replace the `src` value with the Douyin video streaming URL.
>
> The Douyin streaming URL specifies the target video using the `vid` parameter. You can obtain this identifier by opening the video from the [Douyin homepage](https://www.douyin.com/discover) in a desktop browser, then copying the value following `modal_id=` from the address bar. For example:
>
> *==Browser address after opening a Douyin video==*
>
> ```http
> https://www.douyin.com/discover?modal_id=7365002781440085275
> ```
>
> *==Douyin video embed code template==*
>
> ```html
> <iframe src="https://open.douyin.com/player/video?vid=7122698345268743431#portrait" scrolling="no" border="0" frameborder="0" framespacing="0" allowfullscreen="true"></iframe>
> ```

> [!TIP]
>
> Videos from all streaming platforms are displayed in **landscape mode** by default. To display a video in **portrait mode**, simply append `#pt` to the end of the `src` URL in the embed code.

## Tencent Video

*==Embedded Tencent Video==*

<iframe loading="lazy" frameborder="0" src="https://v.qq.com/txp/iframe/player.html?vid=w3533fllb37" allowFullScreen="true"></iframe>

> ###### How do I get the Tencent Video embed code?
>
> ![Get Tencent Video Embed Code](pic/vqq-share-iframe.png#400w)
