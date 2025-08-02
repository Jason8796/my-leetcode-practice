# LeetCode SQL學習筆記:1084. Sales Analysis III
## 問題描述
找出2019年第一季售出的商品，區間包含2019-01-01到2019-03-31。
*   **Product 表** (`product_id`, `produce_name`,`unit_price`)：記錄商品與價格的資訊。
*   **Sales 表** (`seller_id`, `product_id`, `buyer_id`,`sale_date `,`quantity`,`price`)：記錄銷售員、消費者、商品銷售日期、數量與價格之間的關聯。 
## SQL 解決方案
```SQL
SELECT
p.product_id,
p.produce_name
FROM
Product AS p
INNER JOIN
Sales AS s ON p.product_id = s.product_id
GROUP BY p.product_id,p.product_name
HAVING MIN(s.sale_date)>='2019-01-01' AND MAX(s.sale_date)<='2019-03-31'

## 解題思路
主要目標是找出在2019-01-01到2019-03-31銷售的商品id與名稱。解題步驟首先須將相關連表格連接，以便取得每個商品的銷售期間。接著將商品進行分組，並對每個商品的銷售期間取最大、最小值，最後找出在2019-01-01到2019-03-31銷售的商品，得到在此期間銷售的商品id與名稱。

1.確定「答案」要什麼?(SELECT)
銷售商品的id(product_id)與名稱(product_name)
2.數據從「哪裡」來?(FROM)
從Product表跟Sales表來
3.數據「如何連接或組合」(JOIN)
商品名稱在Product表，銷售日期的在Sales表，
我們需要將這兩個表連接起來，連接共同鍵 product_id
4.有「什麼條件要篩選」(WHERE)
這題沒有特定的篩選條件
5.結果需要「如何分組或計算」？ (GROUP BY / HAVING)
題目要求「2019-01-01到2019-03-31」的銷售的商品id與名稱，這意味著需要對商品進行分組，
最後將sales_date使用MAX(column)、MIN(column)聚合函數找出在2019-01-01到2019-03-31銷售的商品
6.結果需要「如何排序或限制」？ (ORDER BY / LIMIT)
題目沒有特定的排序或限制要求

## 學習心得與易錯點
• 聚合函數的應用：理解 MAX(column)、MIN(column)聚合函數是針對 GROUP BY 所定義的每個分組進行計算。
• 在篩選條件時，不能使用WHERE函數，因為還沒將商品進行分組，以及分組後，別忘了使用HAVING函數進行計算在找出銷售期間。

## 商業應用(關於銷售區間)
•商品銷售評估：透過分析每個不同商品的販售期間或數量，可以快速評估商品在各個時間販售的狀況。
例如，如果能知道公司各個商品販售的狀況，便可以根據淡旺季來決定商品的庫存多寡，以將商品的販售效率有所提升，而不至於累積太多不必要的庫存壓力。
•專案時間洞察：長期追蹤這些數據，可以分析公司執行專案的密集區間。這有助於公司在未來規劃專案時，可以預留與配置適當的人數，讓專案都能如期進行。
