---
hidden: true
---

# KYTDESK 仪表盘使用指南

### 一、页面概述

**DESK 仪表盘** 提供可视化图表，从多个维度分析自身风险筛查行为，评估使用情况及风险分布。

***

### 二、功能说明

DESK 仪表盘主要实现以下功能：

* **行为追踪**\
  实时展示在 KYTDESK 中进行风险筛查的次数及趋势。
* **风险洞察**\
  展示筛查过程中命中的风险等级统计及最新动态记录。
* **维度分析**\
  分析常用主网的风险分布情况及“地址 vs 交易”筛查占比。

***

### 三、时间范围选择

<figure><img src="../.gitbook/assets/image (129).png" alt=""><figcaption></figcaption></figure>

可选择以下时间范围对数据进行过滤：

* 近 7 天（默认）

所有指标卡片和图表均根据选定的时间范围动态刷新。

***

### 四、数据指标与图表说明

#### 4.1 数据指标

<figure><img src="../.gitbook/assets/image (130).png" alt=""><figcaption></figcaption></figure>

数据指标用于概览您在 KYTDESK 中的整体筛查情况：

* **当前区间筛查次数**：所选时间范围内，执行的风险筛查总次数
* **当前区间命中风险**：所选时间范围内，筛查结果中命中风险的记录数
* **筛查总次数**：历史全部执行的风险筛查总次数
* **命中风险总数**：历史全部筛查结果中风险记录总数

***

#### 4.2 地址 vs 交易筛查占比（饼图）

<figure><img src="../.gitbook/assets/image (131).png" alt="" width="563"><figcaption></figcaption></figure>

展示所选时间范围内筛查记录中“地址”与“交易哈希”的比例。

***

#### 4.3 告警地址 vs 告警交易筛查占比（饼图）

<figure><img src="../.gitbook/assets/image (132).png" alt="" width="563"><figcaption></figcaption></figure>

展示所选时间范围内命中风险的记录中，“地址”与“交易哈希”的比例，帮助用户识别风险更集中在何处。

***

#### 4.4 每日筛查趋势（折线图）

<figure><img src="../.gitbook/assets/image (133).png" alt=""><figcaption></figcaption></figure>

展示所选时间范围内每日在 KYT DESK 进行风险筛查的频次变化，用于观察个人使用行为的趋势。

***

#### 4.5 风险等级命中统计（饼图/堆叠柱状图）

<div data-full-width="true"><figure><img src="../.gitbook/assets/image (135).png" alt="" width="563"><figcaption></figcaption></figure></div>

<figure><img src="../.gitbook/assets/image (134).png" alt="" width="563"><figcaption></figcaption></figure>

展示所选时间范围内统计命中风险的等级分布情况，支持以下风险等级：

* Severe（严重风险）
* High（高风险）
* Medium（中风险）
* Low（低风险）
* None（无风险）

支持两种展示方式：

* 饼图：展示不同风险等级在整体风险中的占比
* 堆叠柱状图：展示每日不同风险等级的变化趋势

图表可在两种模式之间进行切换。

***

#### 4.6 主网风险统计（堆叠柱状图）

<figure><img src="../.gitbook/assets/image (136).png" alt="" width="563"><figcaption></figcaption></figure>

展示所选时间范围内各主链上不同风险等级的告警分布情况。

***

#### 4.7 最新 10 条风险筛查记录

<figure><img src="../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

模块以列表形式展示最近命中的 10 条风险筛查记录，并自动轮询更新（每 10 秒刷新一次）。

列表信息包括：

* 地址或交易哈希（支持点击跳转至风险档案详情页）
* 主网
* 风险等级
* 风险类型
* 风险标签
* 筛查时间

***

### 五、使用说明

* 页面中的所有统计数据均基于当前账号在 KYT DESK 的筛查记录
* 切换时间范围后，所有图表与数据指标将同步更新
* 点击地址/交易哈希可进入对应的筛查记录列表页面
* 最新风险记录会自动刷新，无需手动操作

希望本手册能帮助您顺利使用 ”DESK 仪表盘” 功能。更好地进行数据分析和决策支持。如有任何疑问或建议，请随时联系我们的客服人员
