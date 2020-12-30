#### 1. Java code  
#### 2. deploy jar and create lambda function  
#### 3. create dynamoDB table  
#### 4. 設定IAM  
-------------------

### 1. Java code  
pom及簡單範例程式如下  
https://github.com/qqdog1/note/blob/main/aws_lambda_java/l2ddb/pom.xml  
https://github.com/qqdog1/note/blob/main/aws_lambda_java/l2ddb/LambdaDynamo.java  
https://github.com/qqdog1/note/blob/main/aws_lambda_java/l2ddb/Person.java  
程式用法看來AWS常常改版  
改版後若上面的方法不行再去google  
AWS自己的文件會有最新的  

### 2. deploy jar and create lambda function  
create 一個lambda function 設定好executor  
mvn package後把jar傳上去  
設定好lambda啟動要讀的class & method  

### 3. create dynamoDB table  
create dynamoDB table  
依這個例子要建立一個table名叫Person  
設定pKey叫id  
datatype為string  

### 4. 設定IAM  
lambda executor要給他讀寫DB的權限  

try it