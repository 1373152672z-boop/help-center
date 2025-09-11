# Trustformer Insights: Explanation of Risk Tags and Risk Sources

## **1. What Information Can Be Retrieved Using the Trustformer System?**

### **1.1 Through Trustformer address searches, two categories of information can be output:**

* **Address:**\
  Includes the TCR credit score of the address, risk types, risk tags, risk sources, and risk nodes (hierarchy levels).
* **Transaction:**\
  Includes the TCR credit score of the transaction, risk types, risk tags, risk sources, and risk nodes (hierarchy levels).

### **1.2 Explanation of Risk Nodes (Hierarchy Levels):**

Risk nodes (hierarchy levels) refer to the hierarchical relationship between the queried address or transaction and associated risky addresses. These could be directly involved counterparties or indirectly linked addresses involved in transactions with potential risks. If the risk is indirect, the node indicates its position and level within the chain of the indirect risk transaction.

## **2. What Can Risk Tags in the Trustformer System Reveal?**

### **2.1 Risk tags help identify:**

* The type of risk associated with the queried address or transaction.
* Whether the risk is direct or indirect.
* Other related tags.

### **2.2 The Trustformer system supports 43 types of risks**, including:

* U.S. government-published sanctions lists (e.g., the SDN list) and regulatory policies referenced from SEC and CFTC. _(The image below illustrates a query result related to U.S. sanctions risk addresses.)_

<figure><img src="../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

* Activities involving hacking, theft, gambling, pornography, illegal trading, darknet transactions, coin mixing, and child exploitation. _(The image below illustrates a query result for theft-related risk addresses.)_

<figure><img src="../.gitbook/assets/image (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

* Risks involving fraudulent financial activities, contract audits, gambling, and scams. _(The image below illustrates a query result for scam-related risk addresses.)_

<figure><img src="../.gitbook/assets/image (2) (1) (1).png" alt=""><figcaption></figcaption></figure>

* Transactions with wallets sanctioned by community-governed public chains or contracts. _(The image below illustrates a query result for risk addresses from TRON’s official community-publicized blacklist.)_

<figure><img src="../.gitbook/assets/image (3) (1) (1).png" alt=""><figcaption></figcaption></figure>

### **2.3 Additional information provided by risk tags includes:**

* Financial regulatory compliance.
* Assessment of the safety of incoming transaction funds.
* Evaluation of compliance with regulatory requirements for incoming funds.
* Identification of potential sanctions risks.
* Detection of Anti-Money Laundering (AML) risks.
* Detection of Counter Financing of Terrorism (CFT) risks.

## **3. What Elements Does the Trustformer System Consider in Risk Sources?**

### **3.1 Risk Categories:**

The Trustformer system can identify 43 types of risks, including hacking, theft, gambling, pornography, illegal trading, darknet transactions, coin mixing, and child exploitation.

### **3.2 Risk Levels:**

* **Direct Risks**
* **Indirect Risks:** The Trustformer system can trace up to five levels of indirect risks.

### **3.3 Risk Traceability:**

The system can trace risks back to their originating source address.
