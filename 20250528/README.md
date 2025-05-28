# Guide to Risk Screening Usage

## 1、URL

[https://kyt.trustformer.info/#/search](https://kyt.trustformer.info/#/search)

## 2、Usage Scenarios

* Detect whether the receiving or sending addresses on the blockchain pose any risks.
* Assess risks associated with blockchain transactions and participants.

## 3、Feature Description

### 3.1 Default Page

<figure><img src=".gitbook/assets/image (87).png" alt=""><figcaption></figcaption></figure>

1\. Product name and its position in the left navigation bar.

2\. **Search Bar**: Enter the target object to be screened into the search bar, and click the \[Screening] button on the right to initiate intelligent risk screening. Currently, the tool supports screening risks associated with regular addresses, contract addresses, and transactions.

3\. Displays the currently supported blockchains for risk screening and the parsed on-chain data.

### 3.2 Risk Screening Results Page

#### 3.2.1 Search Bar

<figure><img src=".gitbook/assets/screenshot-20241121-111137 (3).png" alt=""><figcaption></figcaption></figure>

a. **Search Bar**: Allows users to conveniently modify the object being screened.

#### 3.2.2 Multi-Chain Information Display and Switching

<figure><img src=".gitbook/assets/screenshot-20241121-111137 (4).png" alt=""><figcaption></figcaption></figure>

a.**Multi-Chain Information Switching**: Click on a blockchain name to switch to the risk screening results for that chain.

#### 3.2.3 Basic Information Display

<figure><img src=".gitbook/assets/screenshot-20241121-111137 (8).png" alt=""><figcaption></figcaption></figure>

a. Displays the type of object being screened, categorized into: Address, Contract, or Transaction.&#x20;

b. Shows the detailed hash value of the object being screened.&#x20;

c. Displays the tags associated with the object. Click \[More>] to view all tags. Tags may include: Entity Alias, Entity Type, Behavioral Tags, and Relationship Tags.&#x20;

d. Displays the balance of the address being screened.

<figure><img src=".gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>

e. If the object is a transaction, displays the sender and receiver information, transaction amount, and timestamp.

&#x20;   1.**Sender Information**: If there are multiple senders, a \[![](<.gitbook/assets/screenshot-20240726-111503 (6).png>)] button appears. Click to view all senders.

&#x20;   2.**Receiver Information**: If there are multiple receivers, a \[![](<.gitbook/assets/image (89).png>)] button appears. Click to view all receivers.

#### 3.2.4 Detailed Information

<figure><img src=".gitbook/assets/screenshot-20241121-111137.png" alt=""><figcaption></figcaption></figure>

a.oggle detailed information display. Click the text to switch and view the details of the corresponding category.

3.2.4.1 Trustformer Insights

Risk Detected

<figure><img src=".gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>

a. TCR score of the object being screened. The risk levels and their corresponding score ranges are as follows:

* Good Credit: 600 < Trustformer TCR Score ≤ 1000
* Low Risk: 500 < Trustformer TCR Score ≤ 600
* Medium Risk: 400 < Trustformer TCR Score ≤ 500
* High Risk: 200 < Trustformer TCR Score ≤ 400
* Severe Risk: 0 < Trustformer TCR Score ≤ 200

b. **Risk Tags Display Area**: Click \[More>] to view all risk tags. Risk tags include: Risk Level, Risk Type, Risk Relationship, and Risk Region.\
c. **Risk Source Information Display**: Explains why the object is considered risky in detail.

<figure><img src=".gitbook/assets/image (40).png" alt=""><figcaption></figcaption></figure>

* **Risk Categories**: Supports screening for 43 risk categories.
* **Risk Attribution**: View the risk attribution graph, which visualizes the propagation paths of all risk sources.
* **View All Risk Sources**: If multiple risk sources exist, click \[Risk Details] to view all risk sources.

d. **Behavior Overview**: Describes and displays key behaviors of the object on the blockchain.\
e. **Trustformer Insights Summary**: Summarizes the risk monitoring results.

Good Credit

<figure><img src=".gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure>

a. TCR score of the object being screened. If the score exceeds 600, the result is displayed as "Good Credit."\
b. **Behavior Overview**: Describes and displays key behaviors of the object on the blockchain.\
c. **Insights**: Displays detected risk types.

3.2.4.2 Graph Analysis

<figure><img src=".gitbook/assets/image (37).png" alt=""><figcaption></figcaption></figure>

a. View recent transactions. Click the dropdown to select the maximum number of transactions to display in the graph.\
b. **Graph Tool Area**: Supports fullscreen, zoom in, zoom out, reset, and download.\
c. **Legend**: Explains the meaning of different styles of nodes and lines in the graph.\
d. **Graph Display Canvas**:

* Hover over any node to display its information, including: Entity Alias, Address, and Transaction Information.
* Click any node to copy the address.
* Nodes can be freely dragged and repositioned.

e. **One-Click Fund Tracing**: Provides a shortcut to track funds.

3.2.4.3 Historical Transactions

<figure><img src=".gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>

a. Switch between different categories of historical transactions. Click the text to view detailed historical transactions for the selected category.\
b. **Filter Area**: Click to view detailed historical transactions based on specific filters.\
c. **Filtered Historical Transaction Results Display Area**.

#### 3.2.5 Generate Report

<figure><img src=".gitbook/assets/screenshot-20241121-111137 (1).png" alt=""><figcaption></figcaption></figure>

a. After clicking, a PDF report of the risk screening results for the selected blockchain is generated based on the user's selected conditions.

<figure><img src=".gitbook/assets/image (19).png" alt=""><figcaption></figcaption></figure>

* **Select Report Type**: Choose the report type based on the intended use case.
* **Select Number of Recent Transactions to Display in the Graph Section**.
* Click \[Confirm] to submit the report generation request. Download the report via \[Personal Center] > \[Export Downloads].

<figure><img src=".gitbook/assets/image (64).png" alt=""><figcaption></figcaption></figure>
