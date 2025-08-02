# LeetCode SQL學習筆記:1075. Project Employees I
## 問題描述
找出每個專案所有員工的平均工作年限，並四捨五入到小數點後第2位。
*   **Project 表** (`project_id`, `employee_id`)：記錄專案與員工的關聯。
*   **Employee 表** (`employee_id`, `name`, `experience_years`)：記錄員工資訊及經驗年數 。
## SQL 解決方案
```SQL
SELECT
p.project_id,
ROUND(AVG(e.experience_years),2) AS average_years
FROM
Project AS p
LEFT JOIN
Employee AS e ON p.employee_id=e.employee_id
GROUP BY
p.project_id

## 解題思路
主要目標是計算每個專案的員工平均經驗年數。解題步驟首先須將相關連表格連接，以便取得每個專案中員工的經驗年數。接著對專案進行分組，並對每個專案內的員工經驗年數計算平均值，最後將結果四捨五入至小數點後第二位，得到每個專案的平均經驗年數。

1.確定「答案」要什麼？ (SELECT)
每個專案的 ID (project_id) 和該專案中員工的平均經驗年數
2.數據從「哪裡」來？ (FROM)
從Project表跟Employee表
3.數據「如何連接或組合」？ (JOIN)
專案與員工的關聯在 Project 表，員工的經驗年數在 Employee 表，我們需要將這兩個表連接起來
連接共同鍵 employee_id
4.有「什麼條件」要篩選？ (WHERE)
這題沒有特定的篩選條件
5.結果需要「如何分組或計算」？ (GROUP BY / HAVING)
題目要求「每個專案」的平均經驗年數，這意味著需要對專案project_id 進行分組，
最後將experience_years 使用 AVG() 聚合函數進行計算，
並使用聚合函數ROUND(number, decimal_places)到小數點第二位，算出員工專案的平均工作年數。
6.結果需要「如何排序或限制」？ (ORDER BY / LIMIT)
題目沒有特定的排序或限制要求

## 學習心得與易錯點
• 聚合函數的應用：理解 AVG() 這種聚合函數是針對 GROUP BY 所定義的每個分組進行計算，而不是對整個表計算(這點對於確保數據分析較為重要。)。
• 求出平均專案年數後，可能會忘記要使用聚合函數ROUND，來四捨五入到第二位數

## 商業應用(關於平均數)
•專案人力資源評估：透過分析每個專案的平均經驗年數，PM 可以快速評估專案團隊的整體成熟度。
例如，如果某個新專案的平均經驗年數顯著低於公司平均水平，PM 需要為此專案分配更多資深資源或提供額外指導。
• 專案績效洞察：長期追蹤這些數據，可以分析不同專案內容或團隊經驗的完成效率。這有助於公司在未來規劃專案時，確保專案目標的實現，並配置合適的人力。
