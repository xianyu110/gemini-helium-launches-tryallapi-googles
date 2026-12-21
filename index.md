---
layout: default
title: "gemini-helium 上架 TryAllAPI：Google 新模型已可在模型广场查看并调用"
description: "TryAllAPI 系统公告最近发布了一条「模型上架：gemini-helium」。打开 模型广场 搜索 ，已经能看到这个模型的卡片，点开详情可以查看接口和各分组价格。本文按 2026 年 12 月 21 日（北京时间）模型广场上的页面内容整理，价格之后如有调整，以你调用当天的页面为准。"
---

# gemini-helium 上架 TryAllAPI：Google 新模型已可在模型广场查看并调用

TryAllAPI 系统公告最近发布了一条「模型上架：gemini-helium」。打开 [模型广场](https://tryallapi.com/pricing) 搜索 `gemini-helium`，已经能看到这个模型的卡片，点开详情可以查看接口和各分组价格。本文按 2026 年 12 月 21 日（北京时间）模型广场上的页面内容整理，价格之后如有调整，以你调用当天的页面为准。

![TryAllAPI 系统公告：模型上架：gemini-helium](https://upload.maynor1024.live/file/1797784599837_00-announcement.png)

## gemini-helium 是什么

Google 在 2026 年 12 月 18 日发布了 Gemini Helium，官方的定位是：一流的智能，兼顾速度与效率，面向高并发业务、并行子智能体和各类复杂日常任务。Google 官方博客介绍，Helium 基于 Gemini Hydrogen 改进，在默认思考档位下达到 Hydrogen 的最高智能得分，同时输出 token 减少 40% 以上。

Google AI Studio 的模型文档列出的主要规格如下：

- 模型代码：`gemini-helium`，稳定版
- 输入：文本、图片、视频、音频和文档（PDF、Office、OpenDocument）；输出：文本
- 上下文窗口：输入和输出合计 100 万 token
- 思考强度：五档可配置，分别是 minimal、low、medium、high（默认）和 xhigh
- 视频处理默认自动模式：短视频走静态处理，长视频走智能体式处理
- 支持函数调用、结构化输出、代码执行、Google 搜索接地等能力；不支持图片生成、音频生成和 Live API

TryAllAPI 模型广场上的模型介绍与官方描述一致：

> 一流智能，兼顾速度与效率，适配高并发业务、并行子智能体以及各类复杂日常任务；统一支持 100 万 token 上下文窗口，提供五档可配置思考强度，默认开启自动视频处理。

## 在模型广场找到 gemini-helium

模型广场地址是 [https://tryallapi.com/pricing](https://tryallapi.com/pricing)。在搜索框输入 `gemini-helium`，卡片上显示的信息是：

- 模型名：`gemini-helium`
- 供应商：Google
- 类型：对话
- 标签：对话、识图、工具
- 计费方式：按量计费
- 卡片标价：输入价格 $0.4739/M、补全价格 $2.3700/M、缓存命中价格 $0.0237/M

![TryAllAPI 模型广场搜索 gemini-helium 的结果卡片](https://upload.maynor1024.live/file/1797784603400_01-plaza-search-gemini-helium.png)

## 两种接口格式都能调用

点开卡片后，详情页「API端点」一栏列出了两个接口：

- `POST gemini`：`/v1beta/models/gemini-helium:generateContent`
- `POST openai`：`/v1/chat/completions`

也就是说，已经在用 Gemini 原生格式的项目，或者已经在用 OpenAI 兼容格式的项目，都可以直接把模型名换成 `gemini-helium` 来调用。接口地址使用 `https://tryallapi.com`，请求时带上你在控制台创建的 API Key。

![gemini-helium 模型详情：基本信息、API 端点和分组价格](https://upload.maynor1024.live/file/1797784601034_02-detail-top.png)

## 分组价格一览

详情页「分组价格」按价格从低到高列出了 5 个可用分组，均为按量计费，单位是每 100 万 token（美元）：

| 分组 | 输入价格 | 补全价格 | 缓存命中价格 |
| --- | --- | --- | --- |
| Discounted-Gemini-2（省 68%） | $0.4739 | $2.3700 | $0.0237 |
| Anti-Gemini-2（省 67%） | $0.4950 | $2.4750 | $0.0248 |
| Aistudio-Gemini-2（省 17%） | $1.2380 | $6.1880 | $0.0619 |
| Aistudio-Gemini-3（省 2%） | $1.4560 | $7.2790 | $0.0728 |
| Aistudio-Gemini-4 | $3.1540 | $15.7720 | $0.1577 |

页面上还标注了 auto 分组的调用链路：先走 Aistudio-Gemini-2，再走 Aistudio-Gemini-3。创建令牌时如果指定了分组，就按对应分组的价格计费；实际扣费以控制台的用量记录为准。

![gemini-helium 五个分组的价格明细](https://upload.maynor1024.live/file/1797784606430_03-detail-groups.png)

## 怎么开始用

1. 通过注册链接创建 TryAllAPI 账号：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)
2. 登录后充值额度，并在控制台创建令牌（API Key）
3. 在模型广场搜索 `gemini-helium`，确认分组和价格
4. 在代码或客户端里把模型名设为 `gemini-helium`，选择 Gemini 原生接口或 OpenAI 兼容接口发起请求

想先试用 Google 新模型的朋友，现在就可以注册体验：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)

---

资料来源：TryAllAPI 系统公告与模型广场页面（2026 年 12 月 21 日查看）；Google 官方博客《Introducing Gemini Helium》（2026 年 12 月 18 日）及 Google AI Studio 的 Gemini Helium 模型文档。
