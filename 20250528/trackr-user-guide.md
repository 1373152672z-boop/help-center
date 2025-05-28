# Trackr User Guide

## 1. Website <a href="#id-1.-wang-zhi" id="id-1.-wang-zhi"></a>

[https://kyt.trustformer.info/?#/fundstracking](https://kyt.trustformer.info/?#/fundstracking)

## 2. Usage Scenarios <a href="#id-2.-shi-yong-chang-jing" id="id-2.-shi-yong-chang-jing"></a>

### 2.1 Individual Users: <a href="#id-2.1-ge-ren-diao-cha-di-zhi-bei-wu-ran-de-xiang-xi-jiao-yi-lu-jing" id="id-2.1-ge-ren-diao-cha-di-zhi-bei-wu-ran-de-xiang-xi-jiao-yi-lu-jing"></a>

Investigate detailed transaction paths of potentially contaminated addresses.

### 2.2 Investigators: <a href="#id-2.2-diao-cha-yuan-fen-xi-an-quan-shi-jian-zhong-de-zang-kuan-bei-zhuan-yi-fang-fa-zhui-zong-xiang" id="id-2.2-diao-cha-yuan-fen-xi-an-quan-shi-jian-zhong-de-zang-kuan-bei-zhuan-yi-fang-fa-zhui-zong-xiang"></a>

Analyze methods of illicit fund transfers in security incidents, trace detailed transaction paths, and identify key forensic entities.

### 2.3 Regulatory Authorities: <a href="#id-2.3-jian-guan-ji-gou-zhui-cha-xi-qian-ml-lu-jing-kong-bu-rong-zi-tf-lai-yuan-qu-xiang" id="id-2.3-jian-guan-ji-gou-zhui-cha-xi-qian-ml-lu-jing-kong-bu-rong-zi-tf-lai-yuan-qu-xiang"></a>

Trace money laundering (ML) pathways and the origins and destinations of terrorist financing (TF).

## 3. Feature Descriptions <a href="#id-3.-gong-neng-shuo-ming" id="id-3.-gong-neng-shuo-ming"></a>

### 3.1 Top Search Bar <a href="#id-3.1-ding-bu-sou-suo-kuang" id="id-3.1-ding-bu-sou-suo-kuang"></a>

<figure><img src=".gitbook/assets/image (47).png" alt=""><figcaption></figcaption></figure>

**A. Supported Blockchains:** Displays currently supported blockchains for fund tracking.

**B. Search Box:** Enter the target entity into the search box and click **\[Track]** to start tracking. Tracking supports starting points such as ordinary addresses, contract addresses, and transactions.

### 3.2 Graph Tools Area <a href="#id-3.2-tu-pu-gong-ju-qu" id="id-3.2-tu-pu-gong-ju-qu"></a>

<figure><img src=".gitbook/assets/image (46).png" alt=""><figcaption></figcaption></figure>

Supports full screen, zoom in, zoom out, reset, and download options for graph visualization.

### 3.3 Legend <a href="#id-3.3-tu-li" id="id-3.3-tu-li"></a>

<figure><img src=".gitbook/assets/image (48).png" alt=""><figcaption></figcaption></figure>

Explains the meaning of different styles of nodes and lines in the graph.

### 3.4 Fund Tracking Workspace <a href="#id-3.4-zi-jin-zhui-zong-gong-zuo-qu" id="id-3.4-zi-jin-zhui-zong-gong-zuo-qu"></a>

#### **3.4.1 Bitcoin**

<figure><img src="https://help.trustformer.ai/~gitbook/image?url=https%3A%2F%2F3247884845-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FOTowSu5T85KEE2PPcNqt%252Fuploads%252Fvch8UmNuIlo4MbHmfi9C%252F%25E5%259B%25BE%25E7%2589%25874.png%3Falt%3Dmedia%26token%3Dce624a9a-d241-4fc3-8893-a8c855845331&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=bfbd9ac7&#x26;sv=1" alt=""><figcaption></figcaption></figure>

**A. Address Nodes:** Click any address node to open the address details panel on the right. Nodes are draggable for custom layouts.

**B. BTC Transaction Nodes:** Click any transaction node to open the transaction details panel on the right. Nodes are draggable for custom layouts.

**C. Transaction Relationship Lines:** Line annotations show the amount of BTC sent or received by the address.

**D. Track Fund Source Icon:** Appears when clicking/hovering over an address node. Click **\[Track Fund Source]** to open the source tracking settings panel on the right.

**E. Track Fund Destination Icon:** Appears when clicking/hovering over an address node. Click **\[Track Fund Destination]** to open the destination tracking settings panel on the right.

**F. More Addresses:** Each click displays 5 additional transaction-involved addresses. Numbers on the right indicate undisplayed address counts.

#### **3.4.2** Non-Bitcoin

<figure><img src="https://help.trustformer.ai/~gitbook/image?url=https%3A%2F%2F3247884845-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FOTowSu5T85KEE2PPcNqt%252Fuploads%252Fa7C3mWlpAkPfSsHLzuoh%252F%25E5%259B%25BE%25E7%2589%25875.png%3Falt%3Dmedia%26token%3D197cf2dc-2e35-4d7f-bd37-290e05366e0b&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=18bc11b9&#x26;sv=1" alt=""><figcaption></figcaption></figure>

**A. Address Nodes:** Click any node to open the address details panel on the right. Nodes are draggable for custom layouts.

**B. Track Settings Icon:** Appears when clicking/hovering over an address node. Click **\[Set Conditions for Tracking]** to open the tracking settings panel on the right.

**C. Transaction Relationship Lines:** Line annotations show the number of transactions meeting the conditions between two addresses. Click any line to open the transaction details panel on the right.

### 3.5 Details Panel <a href="#id-3.5-xiang-qing-zhan-shi-qu" id="id-3.5-xiang-qing-zhan-shi-qu"></a>

#### **3.5.1** Address Details

Bitcoin

<figure><img src=".gitbook/assets/screenshot-20240729-160923.png" alt=""><figcaption></figcaption></figure>

**A. Blockchain:** Indicates the chain the address belongs to.

**B. Address Type:** Includes address, contract, exchange, or blacklist.

**C. Bitcoin Wallet:** Shows the wallet associated with the address. Click to view wallet details:

<figure><img src="https://help.trustformer.ai/~gitbook/image?url=https%3A%2F%2F3247884845-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FOTowSu5T85KEE2PPcNqt%252Fuploads%252Fd5xpykoHshf6uosamFV1%252F%25E5%259B%25BE%25E7%2589%25878.png%3Falt%3Dmedia%26token%3Dc7cd7775-688e-4638-99bc-a0c955072478&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=56c1f158&#x26;sv=1" alt=""><figcaption></figcaption></figure>

1. Return to the previous page.
2. Wallet name and description.
3. Number of addresses and address details in the wallet.

**D. Entity Name:**

**E. Address Profiling Tags:** Includes risk, behavior, and relationship tags.

**F. Current Tracking Conditions:** Shows current tracking conditions. Click **\[Fund Destination]** or **\[Fund Source]** to switch between condition views.

Non-Bitcoin

<figure><img src="https://help.trustformer.ai/~gitbook/image?url=https%3A%2F%2F3247884845-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FOTowSu5T85KEE2PPcNqt%252Fuploads%252FzVHwMfinguAY4NdzOeAe%252F%25E5%259B%25BE%25E7%2589%25879.png%3Falt%3Dmedia%26token%3D57e201f3-bdb7-4835-898a-a34c80e1a337&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=ef2b7607&#x26;sv=1" alt=""><figcaption></figcaption></figure>

**A. Blockchain:** Displays multiple icons for multi-chain addresses.

**B. Address Type:** Includes address, contract, exchange, or blacklist.

**C. Entity Name:**

**D. Address Profiling Tags:** Includes risk, behavior, and relationship tags.

**E. Current Tracking Conditions:** Click **\[Fund Destination]** or **\[Fund Source]** to switch between condition views.

**3.5.2 Tracking Condition Settings**

_Bitcoin_

<figure><img src="https://help.trustformer.ai/~gitbook/image?url=https%3A%2F%2F3247884845-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FOTowSu5T85KEE2PPcNqt%252Fuploads%252F0zk9VUZUD6Y7IqC02KY8%252F%25E5%259B%25BE%25E7%2589%258710.png%3Falt%3Dmedia%26token%3D00c36cf0-632d-4197-8581-2dacfa0e187f&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=a0beec8b&#x26;sv=1" alt=""><figcaption></figcaption></figure>

**A. Title:** _Track Fund Destination/Track Fund Source._

**B. Time Range:** Set the transaction time range for tracking.

**C. Token Type:** Specify the type of tokens to track. Leave blank for all tokens.

**D. Token Amount Range:** Specify the token transaction amount range. Includes minimum and maximum values; leave blank for no limits.

**E. Counterparty Type:** Specify transaction counterparty type, such as address, contract, exchange, or blacklist.

**F. Reset:** Click **\[Reset]** to restore default settings.

**G. Track:** Click **\[Track]** to display tracking results matching the conditions in the graph area.

_Non-Bitcoin_

*

<figure><img src="https://help.trustformer.ai/~gitbook/image?url=https%3A%2F%2F3247884845-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FOTowSu5T85KEE2PPcNqt%252Fuploads%252FnpC4hnFPEVq28e6izCKB%252F%25E5%259B%25BE%25E7%2589%258711.png%3Falt%3Dmedia%26token%3D522467c7-7ac6-4ba7-bd01-72f9780a3876&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=d127eacb&#x26;sv=1" alt=""><figcaption></figcaption></figure>

**A. Toggle Tracking Conditions:** Switch between _Fund Destination_ and _Fund Source._

**B. Time Range:** Set the transaction time range for tracking.

**C. Token Type:** Specify the type of tokens to track. Leave blank for all tokens.

**D. Token Amount Range:** Specify the token transaction amount range. Includes minimum and maximum values; leave blank for no limits.

**E. Counterparty Type:** Specify transaction counterparty type, such as address, contract, exchange, or blacklist.

**F. Reset:** Click **\[Reset]** to restore default settings.

**G. Track:** Click **\[Track]** to display tracking results matching the conditions in the graph area.

**3.5.3 Transaction Details**

_Bitcoin_

<figure><img src="https://help.trustformer.ai/~gitbook/image?url=https%3A%2F%2F3247884845-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FOTowSu5T85KEE2PPcNqt%252Fuploads%252F14cDe0gH07T1IprenK3c%252F%25E5%259B%25BE%25E7%2589%258712.png%3Falt%3Dmedia%26token%3D06065065-5ee2-4525-bfde-7cf4f3276193&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=47e6c0cb&#x26;sv=1" alt=""><figcaption></figcaption></figure>

**A. Expand/Collapse:** Toggle the details panel display.

**B. Basic Transaction Information:**

**C. Address Details:** Scroll to view more addresses involved in the transaction.

Non-Bitcoin

<figure><img src="https://help.trustformer.ai/~gitbook/image?url=https%3A%2F%2F3247884845-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FOTowSu5T85KEE2PPcNqt%252Fuploads%252FBiGyBl3WVMMSgZ8IR6OM%252F%25E5%259B%25BE%25E7%2589%258713.png%3Falt%3Dmedia%26token%3De58d2aea-005f-4208-982f-73eeee7d47c1&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=414659df&#x26;sv=1" alt=""><figcaption></figcaption></figure>

**A. Address Details:** Arrows indicate the flow of funds.

**B. Address Aliases:**

**C. Transaction Filter Options:** For high transaction volumes between two addresses, use filters to locate specific transactions:

<figure><img src="https://help.trustformer.ai/~gitbook/image?url=https%3A%2F%2F3247884845-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FOTowSu5T85KEE2PPcNqt%252Fuploads%252FUU5CgNGCEcjRxgYep1jp%252F%25E5%259B%25BE%25E7%2589%258714.png%3Falt%3Dmedia%26token%3Db07307bd-44d3-433d-bcd0-5f67ea072201&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=e8422e4f&#x26;sv=1" alt=""><figcaption></figcaption></figure>

1. Return to the previous page.
2. **Token Filter:** Drop-down menu shows the token types involved. Single selection.
3. **Transaction Amount Range:** Includes minimum and maximum values; leave blank for no limits.
4. **Transaction Time Range:** Includes start and end times; leave blank for no limits.

**D. Transaction Details:** View all transactions meeting the conditions. Scroll to see more details.
