# 风险筛查使用指南

1、网址

[https://kyt.trustformer.info/#/search](https://kyt.trustformer.info/#/search)

## 2、使用场景

* 对交易或地址（包括普通地址、合约地址）进行风险识别与安全评估；
* 判断地址或交易是否与已知风险实体或黑名单存在关联；
* 快速筛查可疑地址/交易是否涉及欺诈、洗钱、诈骗、制裁等高风险行为；
* 辅助合规审查、客户尽职调查（CDD/KYC）、反洗钱（AML）等业务场景。

## 3、功能说明

### 3.1 默认页面

<figure><img src=".gitbook/assets/image (84).png" alt=""><figcaption></figcaption></figure>

**页面结构：**

1. **模块入口**
   * 在首页或者左侧导航栏中，点击【Risk Screening】进入风险筛查模块。
2. **搜索框功能**
   * 输入地址、合约或交易哈希后，点击【Screening】按钮进行风险筛查。
   * 当前支持链上普通地址、合约地址、交易的智能风险筛查。
3. **支持链展示区**
   * 显示当前支持的主流公链及其链上数据解析状态，包括：Ethereum、Bitcoin、BNB Chain、Tron 等
   * 动态更新支持链数量及数据解析覆盖度。

### 3.2 风险筛查结果页

#### 3.2.1 搜索与链切换区域

<figure><img src=".gitbook/assets/screenshot-20250701-162950.png" alt=""><figcaption></figcaption></figure>

**a. 搜索框**：\
&#x20;     允许用户快速修改被检测对象，无需返回首页；

**b. 多链切换**：\
&#x20;     支持跨链筛查，点击不同链名称，即可查看该链下的检测结果。

#### 3.2.2 基础信息展示区

<figure><img src=".gitbook/assets/screenshot-20250701-162643 (1) (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/screenshot-20250701-164026.png" alt=""><figcaption></figcaption></figure>

根据检测对象的类型（地址 / 合约 / 交易）展示不同字段：

**a. 对象类型识别**：Address / Contract / Transaction；

**b. 哈希值展示**：展示完整地址或交易哈希值；

**c. 标签信息**：

* 展示实体别名、实体类型（如交易所、DEX、黑客地址等）；
* 行为标签（如高频交易、混币等）；
* 关系标签（如属于某组织、与特定实体有关联）；
* 点击【More >】查看所有标签；

**d. 交易信息（适用于交易类对象）**：

* 发送方、接收方地址；
* 主链币交易数量、交易时间；

**e. 地址资产概况（适用于地址类对象）**：

* 当前资产余额（含主链币、稳定币）；
* 历史交易次数、首次交易时间、最近交易时间；

**f. 合约信息（适用于合约类对象）**：

* 创建合约的地址与对应交易哈希；
* 关联代币；
* 合约累计交易次数；

<figure><img src=".gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

**g. Bitcoin 特殊场景支持**：

* 若交易存在多个输入/输出地址，点击【![](<.gitbook/assets/screenshot-20240726-111503 (6).png>)】可查看全部地址明细。

#### 3.2.3 详细信息模块

<figure><img src=".gitbook/assets/screenshot-20250701-162643.png" alt=""><figcaption></figcaption></figure>

分为三个子模块，分别提供不同维度的Trustformer 洞察、图谱分析、交易详情:

3.2.3.1 Trustformer洞察

信用良好

<figure><img src=".gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>



* TCR评分高于600分，Trustformer洞察结果展示信用良好。

有风险

<figure><img src=".gitbook/assets/screenshot-20250701-172057 (2).png" alt=""><figcaption></figcaption></figure>

**a. TCR评分**

* 风险评分范围：0\~1000，分为五级：
  * 信用良好（Good）：600 < TCR ≤ 1000
  * 低风险（Low）：500 < TCR ≤ 600
  * 中风险（Medium）：400 < TCR ≤ 500
  * 高风险（High）：200 < TCR ≤ 400
  * 严重风险（Severe）：0 < TCR ≤ 200

**b. 风险类型**

* 展示对象涉及的风险类型，如诈骗、勒索、洗钱、制裁等；
* 支持风险地域展示，识别是否涉及高风险国家或受限地区。
* **“Linked” 风险标识**
  * 若对象与黑名单账户存在间接或直接关联，标注“linked”标签

**c. 风险标签区**

* 点击【Explore More >】查看对象的所有风险标签，包括等级、类型、路径等信息维度。

**d. 风险概览与来源说明**

* 汇总风险信息；
* 支持生成 PDF 格式的《风险筛查报告》：点击【Generate Risk Screening Report】即可生成。

**e. 代币转账记录**

* 若对象为交易类型，展示该交易中的代币流转信息，点击【Explore More >】查看更多。

**f. 关联风险链条**

* 显示对象与黑名单实体的所有直接或间接联系路径；
* 仅在对象存在黑名单关联交易时展示。



3.2.3.2 图谱分析

<figure><img src=".gitbook/assets/image (34).png" alt=""><figcaption></figcaption></figure>

**a. 交易数量设置**

* 可选择分析的交易条数（例如最近1笔、5笔、10笔）；

**b. 图谱工具栏**

* 支持：全屏、放大、缩小、重置视图、导出图片等操作；

**c. 图例说明**

* 用图标或颜色区分：普通地址、黑名单地址、中心节点、交易路径等信息；

**d. 图谱交互功能**

* 悬停节点查看详情：别名、地址、交易方向；
* 单击节点可复制地址；
* 节点支持拖动，自由调整图谱结构；

**e. 跳转至资金追踪功能**

* 一键跳转至【资金追踪】模块，继续追踪可疑资金流向。



3.2.3.3 历史交易记录

<figure><img src=".gitbook/assets/image (107).png" alt=""><figcaption></figcaption></figure>

**a. 交易分类切换**

* 按交易类型进行切换查看：如主交易、内部交易、代币转账；

**b. 交易列表展示**

* 显示符合筛选条件的交易详情：包括时间、发送/接收地址、交易币种及数量、交易哈希等。

#### 3.2.4 生成报告

<figure><img src=".gitbook/assets/screenshot-20250701-162643 (1).png" alt=""><figcaption></figcaption></figure>

* 点击【Generate Report】，系统将基于当前筛查对象和选定链生成风险筛查报告（PDF 格式）；
* 所有已生成的报告可前往【Personal】 > 【Export Download】页面集中下载与管理。

<figure><img src=".gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

如需了解更多功能模块说明，例如资金追踪、黑名单申诉、交易图谱等，请参阅《Trustformer KYT 用户手册》其他章节。

希望本手册能帮助您顺利使用Trustformer KYT的“ 风险筛查”功能。如有任何疑问或建议，请随时联系我们的客服人员。让我们一起为打造一个更准确、更可靠的Trustformer KYT而努力！
