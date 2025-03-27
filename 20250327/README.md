# 风险检测使用指南

### 1、网址 <a href="#id-1-wang-zhi" id="id-1-wang-zhi"></a>

[https://kyt.trustformer.info/#/search](https://kyt.trustformer.info/#/search)

### 2、使用场景 <a href="#id-2-shi-yong-chang-jing" id="id-2-shi-yong-chang-jing"></a>

• 检测链上收款地址或付款地址是否存在潜在风险。

• 检测链上交易及其参与方的风险情况。

### 3、功能说明 <a href="#id-3-gong-neng-shuo-ming" id="id-3-gong-neng-shuo-ming"></a>

#### 3.1 默认页面 <a href="#id-3.1-mo-ren-ye-mian" id="id-3.1-mo-ren-ye-mian"></a>

<figure><img src=".gitbook/assets/image (11).png" alt=""><figcaption></figcaption></figure>

* **a. 产品名称及导航位置**\
  显示产品的名称以及在左侧导航栏中的具体位置。
* **b. 搜索框**\
  用户可在搜索框中输入待检测的对象，点击右侧【Search】按钮，启动智能风险检测。目前支持普通地址、合约地址以及交易的风险检测。
* **c. 支持链信息**\
  显示当前支持风险检测的链及已解析的链上数据。

#### 3.2 风险检测结果页面 <a href="#id-3.2-feng-xian-jian-ce-jie-guo-ye-mian" id="id-3.2-feng-xian-jian-ce-jie-guo-ye-mian"></a>

**3.2.1 搜索**

<figure><img src=".gitbook/assets/WX20250325-170320 (1) (2).png" alt=""><figcaption></figcaption></figure>

* **a. 搜索框**\
  方便用户修改待检测对象。
* **b. 多链信息切换**\
  点击链名称，切换至对应链的风险检测结果。

**3.2.2 基础信息展示**

<figure><img src=".gitbook/assets/WX20250325-170950.png" alt=""><figcaption></figcaption></figure>

* **a. 检测对象类型**\
  支持以下类型：地址、合约、交易。
* **b. 对象详情**\
  展示检测对象类型及其详细哈希值。
* **c. 对象标签**\
  展示对象标签信息，点击【More>】查看全部风险标签，包括实体别名、实体类型、行为标签、关系标签等。
* **d. 黑名单申诉**\
  用户可提交申诉请求。
* **e. 地址类型对象**\
  显示当前余额、折算的 USDT 和 USDC 余额，以及总余额。

<figure><img src=".gitbook/assets/WX20250325-174120.png" alt=""><figcaption></figcaption></figure>

* **f. 交易类型对象**\
  展示交易的发送方和接收方信息：
  1. 发送方：若有多个发送方，提供【![](<.gitbook/assets/image (6).png>)】按钮查看全部发送方。
  2. 接收方：若有多个接收方，提供【![](<.gitbook/assets/image (4).png>)】按钮查看全部接收方。



**3.2.3 详细信息**

<figure><img src=".gitbook/assets/WX20250325-180945 (1).png" alt=""><figcaption></figcaption></figure>

* **a. 信息分类切换**\
  点击分类文案，查看对应分类的详细信息。



3.2.3.1 Trustformer洞察

有风险

<figure><img src=".gitbook/assets/WX20250325-181512.png" alt=""><figcaption></figcaption></figure>

* a.**TCR评分：**&#x5C55;示对象的风险评分，评分等级及范围如下：
  * 信用良好 600＜Trustformer TCR 评分 ≤1000
  * 低风险 500＜Trustformer TCR 评分 ≤600
  * 中风险 400＜Trustformer TCR 评分 ≤500
  * 高风险 200＜Trustformer TCR 评分 ≤400
  * 严重风险 0＜Trustformer TCR 评分 ≤200
* b.**风险标签**

&#x20;      显示风险标签信息，点击【More>】查看全部标签，包括风险层级、风险类型、风险关系、风险地域等。

* c.**Trustformer洞察总结**

&#x20;      概述风险检测结果。

<figure><img src=".gitbook/assets/WX20250325-182148.png" alt=""><figcaption></figcaption></figure>

* **风险来源：**&#x8BF4;明检测对象的风险来源，包括：
  1. 风险类别（支持 43 类风险检测）。
  2. 风险溯源（展示风险源头、风险金额及占比、风险路径等）。
  3. 查看所有风险来源：若存在多个风险来源，点击【Risk Details】查看全部详情。
  4. 风险归因：点击查看风险归因图谱，使用可视化图谱展示风险传导路径。
  5. 生成风险筛查报告。
* e.**行为概览**

&#x20;      是对被检测对象在链上一些关键行为的说明和展示。

信用良好

<figure><img src=".gitbook/assets/WX20250325-183521.png" alt=""><figcaption></figcaption></figure>

* **a. TCR评分**\
  评分大于 600，展示为信用良好的结果样式。
* **b. 行为概览**\
  总结链上关键行为信息。
* **c. 洞察结果**\
  展示已通过检测的风险类型。
* **d.** 生成报告\
  成风险筛查报告。

3.2.3.2 历史交易

<figure><img src=".gitbook/assets/WX20250325-184031.png" alt=""><figcaption></figcaption></figure>

* **a. 历史交易切换**\
  点击分类文案，查看对应类型的历史交易详情。
* **b. 条件筛选**\
  可筛选发送方、接收方，点击 "ALL" 展示全部数据。
* **c. 筛选结果**\
  显示筛选后的历史交易记录，蓝色字体可快速启动风险检测。
* **d. 合约地址标识**\
  使用 icon 标注合约地址。

3.2.3.3 图谱分析

<figure><img src=".gitbook/assets/WX20250325-184740 (1).png" alt=""><figcaption></figcaption></figure>

* **a. 最近交易数**\
  点击下拉菜单，选择图谱中展示的交易条数上限。
* **b. 图谱工具**\
  提供全屏、放大、缩小、复位、下载图像功能。
* **c. 图例说明**\
  展示图谱中节点和线条样式的含义。
* **d. 图谱画布**
  * 节点悬停：显示节点信息，包括实体别名、地址、交易信息等。
  * 单击节点：支持地址复制。
  * 节点拖动：自由调整布局。
* **e. 一键资金追踪**\
  跳转至资金追踪页面。



**3.2.4 生成风险筛查报告**

<figure><img src=".gitbook/assets/WX20250325-185350.png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/WX20250325-185506.png" alt=""><figcaption></figcaption></figure>

* **a. PDF报告生成**\
  根据用户选择条件，生成当前链的风险检测结果报告。
* **b. 下载报告**\
  点击【Confirm】提交生成请求，前往【个人中心】-【导出下载】下载报告。
