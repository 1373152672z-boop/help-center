# 风险筛查使用指南

## 1、网址

[https://kyt.trustformer.info/#/search](https://kyt.trustformer.info/#/search)

## 2、使用场景

* 检测链上的收款地址或者付款地址是否存在风险。
* 检测链上的交易及交易参与者是否存在风险。

## 3、功能说明

### 3.1 默认页面

<figure><img src=".gitbook/assets/image (84).png" alt=""><figcaption></figcaption></figure>

1\. 该产品名称及在左侧导航中的位置。

2\. 搜索框。将被检测对象输入搜索框，点击右侧【Screening】开始智能风险筛查。目前支持对普通地址、合约地址、交易的风险筛查。

3\. 展示目前已支持风险筛查的链和已解析的链上数据。

### 3.2 风险筛查结果页面

#### 3.2.1 搜索框

<figure><img src=".gitbook/assets/screenshot-20250701-162643.png" alt=""><figcaption></figcaption></figure>

a. 搜索框。便捷用户更改被检测对象。

#### 3.2.2 多链信息展示和切换

<figure><img src=".gitbook/assets/screenshot-20250701-162950 (2).png" alt=""><figcaption></figcaption></figure>

a.多链信息展示切换。点击链名称，可切换至对应链的风险筛查结果。

#### 3.2.3 基础信息展示

<figure><img src=".gitbook/assets/screenshot-20250701-162643 (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/screenshot-20250701-162950 (3).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/screenshot-20250701-164026.png" alt=""><figcaption></figcaption></figure>

a.展示被检测对象类型。分为：地址、合约、交易。

b.展示被检测对象的详细哈希值。

c.展示被检测对象标签，点击【More>】可查看全部标签。标签包含：实体别名、实体类型、行为标签、关系标签等。

d.展示被检测交易的发送方、接收方、交易主链币数量和交易时间。

。

<figure><img src=".gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

e.被检测对象类型为交易，展示交易的发送方和接收方信息，以及交易的数量和时间。

&#x20;   1.展示交易发送方信息。当存在多个发送方时，出现【![](<.gitbook/assets/screenshot-20240726-111503 (6).png>)】按键，点击可查看全部发送方。

&#x20;   2.展示交易接收方信息。当存在多个接收方时，出现【![](<.gitbook/assets/screenshot-20240726-111503 (7).png>)】按键，点击可查看全部接收方。

#### 3.2.4 详细信息

<figure><img src=".gitbook/assets/screenshot-20241121-111137.png" alt=""><figcaption></figcaption></figure>

a.详细信息展示切换。点击文案，切换查看对应分类详情。

3.2.4.1 Trustformer洞察

有风险

<figure><img src=".gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

a.被检测对象TCR评分。风险等级及对应分值区间如下：

信用良好 600＜Trustformer TCR 评分 ≤1000

低风险 500＜Trustformer TCR 评分 ≤600

中风险 400＜Trustformer TCR 评分 ≤500

高风险 200＜Trustformer TCR 评分 ≤400

严重风险 0＜Trustformer TCR 评分 ≤200

b.风险标签展示区。点击【More>】查看全部风险标签。风险标签包含：风险层级、风险类型、风险关系、风险地域等。

c.风险来源信息展示区，用于向用户说明被检测对象有风险的详细原因。

<figure><img src=".gitbook/assets/image (37).png" alt=""><figcaption></figcaption></figure>

&#x20;   1.风险类别。支持43类风险筛查。

&#x20;   2.风险归因。查看风险归因图谱，运用数据可视化图谱展示全部风险来源的风险传导路径。

&#x20;   3.查看全部风险来源。当被检测对象存在多个风险来源时，点击【Risk Details】查看全部风险来源。

d.行为概览，是对被检测对象在链上一些关键行为的说明和展示。

e.Trustformer洞察总结。概述风险监测结果。

信用良好

<figure><img src=".gitbook/assets/image (14).png" alt=""><figcaption></figcaption></figure>

a.被检测对象TCR评分。因被调查对象高于600分，Trustformer洞察结果展示信用良好样式。

b.行为概览，是对被检测对象在链上一些关键行为的说明和展示。

c.洞察，展示已通过检测的风险类型。

3.2.4.2 图谱分析

<figure><img src=".gitbook/assets/image (34).png" alt=""><figcaption></figcaption></figure>

a.查看最近交易数，点击下拉，选择图谱展示的交易条数上限。

b.图谱工具区，支持全屏、放大、缩小、复位还原、下载图片。

c.图例，用于说明图谱中不同样式节点或线所代表的含义。

d.图谱展示画布。

￮ 任意节点悬停，展示对应节点信息，包含：实体别名、地址、交易信息。

￮ 单击图谱中任意节点，可进行地址复制。

￮ 任意节点可拖动，自由排版。

e.一键前往资金追踪。

3.2.4.3 历史交易

<figure><img src=".gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>

a.不同分类的历史交易展示切换。点击文案，切换查看对应分类的历史交易详情。

b.条件筛选区。点击查看对应条件的历史交易详情。

c.历史交易筛选结果展示区。

#### 3.2.5 生成报告

<figure><img src=".gitbook/assets/screenshot-20241121-111137 (1).png" alt=""><figcaption></figcaption></figure>

a.点击后，将按照用户选择的条件，对检测对象在当前选中链的风险筛查结果生成PDF格式报告。

<figure><img src=".gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>

&#x20;   1.选择生成报告的类型。用户依据报告使用场景，选择适合的报告类型。

&#x20;   2.选择报告中图谱部分需要展示的最近交易数上限。

&#x20;   3.点击【Confirm】提交生成报告请求，下载报告请前往【个人中心】-【导出下载】进行下载。

<figure><img src=".gitbook/assets/image (61).png" alt=""><figcaption></figcaption></figure>
