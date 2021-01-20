#### 1. python code  
#### 2. deploy  
#### 3. create dynamoDB table  
#### 4. 設定IAM  
---
### 1. python code  
程式如下  
需安裝boto3  
https://github.com/qqdog1/note/blob/main/aws_lambda_java/l2ddb/main.py  
### 2. deploy  
deploy上去不需要把boto3包到zip  
### 3. create dynamoDB table  
create dynamoDB table
依這個例子要建立一個table名叫Person
設定pKey叫id
datatype為string
### 4. 設定IAM  
lambda executor要給他讀寫DB的權限