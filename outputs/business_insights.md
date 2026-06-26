Task 2: Create Calculated Fields

Calculate field

1) Profit Margin	Profit divided by sales

 = profit/sales

2) Cost	Sales minus profit

 = sales - profit 


3) Average Order Value	Sales divided by number of orders or customers, as appropriate

= Sum of sales / count of unique order id 


4) Return Rate	Returned orders divided by total orders

= COUNTD(IF [return_flag] = 1 THEN [orderid] END) / COUNTD([orderid])


5)Shipping Delay Bucket	Categorize delivery days into meaningful buckets

IF [Delivery Days] = 0 THEN "0 (On-Time)"
ELSEIF [Delivery Days] <= 3 THEN "1-3 Days"
ELSEIF [Delivery Days] <= 7 THEN "4-7 Days"
ELSE "8+ Days"
END


Task 8: Write Business Insights



Observation from dashboard
Data evidence
Business interpretation
Recommended action or follow-up question


Sales trend

A) Regional performance
    Sales and profit is highest in south (64.69 Mn) and followed by north (54.56 Mn) ,west (48.91 Mn) and east(48.86 Mn)

B) Category or sub-category profitability
   ALL 3 Technology category is profitability is high Phone (18.5%),Accessories(18.3%),Machines (18.1%),Copiers(18.0%) followed by office supplies and furniture

C) Customer segment behavior
   Even though sales , profit shows clear leading zone and category & subcategory all 3 segment consumer (15.3%),corporate (15.2%),homeoffice(15.5%) profit marging is same and return rate is also hight avarage 4 % 

D) Discount impact
   Discount vs profit analysis shows even a 0 discount profit was good and high discount profit was less 

E) Shipping or delivery performance
    There is high numbers of order 92% (3823) reflect  delay in shipping with 1 to 7 days which needs to reduce. 

F) Return pattern
   Return rate is high in home office (5.67%) followed by corporate (15.2%) and consumer (15.3%)

G) Business risk or opportunity
   There is huge scopr to improve delay in shipping which is leading cancellation also discount % is reducing profit marging and irrelvant to sales hence across segment we can standard discount and base on demand