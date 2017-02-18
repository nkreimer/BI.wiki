In data warehouse design, frequently we run into a situation where there are yes/no indicator fields in the source system. Through business analysis, we know it is necessary to keep such information in the fact table. However, if keep all those indicator fields in the fact table, not only do we need to build many small dimension tables, but the amount of information stored in the fact table also increases tremendously, leading to possible performance and management issues. 

Junk dimension is the way to solve this problem. In a junk dimension, we combine these indicator fields into a single dimension. This way, we'll only need to build a single dimension table, and the number of fields in the fact table, as well as the size of the fact table, can be decreased. The content in the junk dimension table is the combination of all possible values of the individual indicator fields. 

Let's look at an example. Assuming that we have the following fact table: 

* Customer_ID
* Product_ID
* Txn_ID
* Store_ID
* Txn_Code
* Coupon_Ind
* Prepay_Ind
* Txn_Amt

In this example, TXN_CODE, COUPON_IND, and PREPAY_IND are all indicator fields. In this existing format, each one of them is a dimension. Using the junk dimension principle, we can combine them into a single junk dimension, resulting in the following fact table: 

* Customer_ID
* Product_ID
* Txn_ID
* Store_ID
* Junk_ID
* Txn_Amt

Note that now the number of dimensions in the fact table went from 7 to 5. 

The content of the junk dimension table would look like the following: 

| Junk_ID | Txn_Code | Coupon_Ind | Prepay_Ind |
|---------|----------|------------|------------|
|1|1|Y|Y|
|2|2|Y|Y|

