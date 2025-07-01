# 风险筛查使用指南

1、网址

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

#### 3.2.1 搜索框和多链切换

<figure><img src=".gitbook/assets/screenshot-20250701-162950.png" alt=""><figcaption></figcaption></figure>

a. 搜索框。便捷用户更改被检测对象。

b.多链信息展示切换。点击链名称，可切换至对应链的风险筛查结果。

#### 3.2.2 基础信息展示

<figure><img src=".gitbook/assets/screenshot-20250701-162643 (1) (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/screenshot-20250701-164026.png" alt=""><figcaption></figcaption></figure>

a.展示被检测对象类型。分为：地址、合约、交易。

b.展示被检测对象的详细哈希值。

c.展示被检测对象标签，点击【More>】可查看全部标签。标签包含：实体别名、实体类型、行为标签、关系标签等。

d.展示被检测交易的发送方、接收方、交易主链币数量和交易时间。

e. 展示被检测地址的当前币种余额、稳定币余额、总余额、最新一次交易时间、首次交易时间、交易次数

f. 展示被检测合约的创建该智能合约的地址、创建该智能合约的交易哈希、对应代币、该合约交易次数

<figure><img src=".gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

g. Bitcoin链的发送方或者接收方存在多个时，出现【![](<.gitbook/assets/screenshot-20240726-111503 (6).png>)】按键，点击可查看全部发送方。

#### 3.2.3 详细信息

<figure><img src=".gitbook/assets/screenshot-20250701-162643.png" alt=""><figcaption></figcaption></figure>

a.详细信息展示Trustformer 洞察、图谱分析、交易详情。点击文案，切换查看对应分类详情。

3.2.3.1 Trustformer洞察

有风险

<figure><img src=".gitbook/assets/screenshot-20250701-172057.png" alt=""><figcaption></figcaption></figure>

a.被检测对象TCR评分。风险等级及对应分值区间如下：

信用良好 600＜Trustformer TCR 评分 ≤1000

低风险 500＜Trustformer TCR 评分 ≤600

中风险 400＜Trustformer TCR 评分 ≤500

高风险 200＜Trustformer TCR 评分 ≤400

严重风险 0＜Trustformer TCR 评分 ≤200

b. 风险类型。包括：风险类型风、风险地域

**“linked” 风险传导标识：**&#x5F53;地址或交易因与黑名单账户关联而产生风险时，我们将通过“linked”标签予以明确标注，让您一眼识别间接风险。

c.风险标签展示区。点击【explore more>】查看全部风险标签。风险标签包含：风险层级、风险类型、风险关系、风险地域等。

<figure><img src=".gitbook/assets/screenshot-20250701-172057 (1).png" alt=""><figcaption></figcaption></figure>

d.风险来源。概括性的总结当前哈希的风险

&#x20;   Generate Risk Screening Report: 生成风险报告，导出pdf

e. 代币转账。只存在类型是交易的检测对象

f. 关联风险。详细展示每一条的风险来源。当前hash直接或者间接与黑名单发生关联交时才显示。



信用良好

<figure><img src=".gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

a.被检测对象TCR评分。因被调查对象高于600分，Trustformer洞察结果展示信用良好样式。

c.洞察，展示已通过检测的风险类型。

3.2.3.2 图谱分析

<figure><img src=".gitbook/assets/image (34).png" alt=""><figcaption></figcaption></figure>

a.查看最近交易数，点击下拉，选择图谱展示的交易条数上限。

b.图谱工具区，支持全屏、放大、缩小、复位还原、下载图片。

c.图例，用于说明图谱中不同样式节点或线所代表的含义。

d.图谱展示画布。

￮ 任意节点悬停，展示对应节点信息，包含：实体别名、地址、交易信息。

￮ 单击图谱中任意节点，可进行地址复制。

￮ 任意节点可拖动，自由排版。

e.一键前往资金追踪。

3.2.3.3 历史交易

<figure><img src=".gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>

a.不同分类的历史交易展示切换。点击文案，切换查看对应分类的历史交易详情。

b.条件筛选区。点击查看对应条件的历史交易详情。

c.历史交易筛选结果展示区。

#### 3.2.4 生成报告

<figure><img src=".gitbook/assets/screenshot-20250701-162643 (1).png" alt=""><figcaption></figcaption></figure>

a.点击后，将按照用户选择的条件，对检测对象在当前选中链的风险筛查结果生成PDF格式报告。

下载报告请前往【personal】-【Export Download】进行下载。

<figure><img src=".gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>
