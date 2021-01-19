#### 1. install boto3  
#### 2. code and zip    
#### 3. 設定IAM invoke權限  
#### 4. 設定lambda環境變數  
---
### 1. install boto3  
pip install boto3  
這邊沒有指定-t是因為boto3是AWS開發的  
lambda環境上會有不用特別安裝到特定資料夾包起來  
https://boto3.amazonaws.com/v1/documentation/api/latest/guide/quickstart.html  

### 2. code and zip  
https://github.com/qqdog1/note/blob/main/aws_lambda_java/l2lp/main.py  

zip起來  
zip的時候注意, boto3的程式可以不用包, 那是AWS的內建了  

### 3. 設定IAM invoke權限  
lambda invoke 權限記得開  

### 4. 設定lambda環境變數  
範例程式是linebot要設定token and secret  
