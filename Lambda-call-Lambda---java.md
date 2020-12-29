#### 1. 先寫兩隻lambda程式在本機並打包  
#### 2. 建立兩個lambda function
#### 3. 設定環境變數
#### 4. 設定IAM權限
------------------
### 1. 先寫兩隻lambda程式在本機並打包    
一直回傳字串  
https://github.com/qqdog1/note/blob/main/aws_lambda_java/l2l/SimpleLambdaAck.java  
另一個就是caller  
caller程式上網查也是有多次改版過了  
以前直接new instance現在要用builder  
https://github.com/qqdog1/note/blob/main/aws_lambda_java/l2l/SimpleLambdaCaller.java  
mvn package  
https://github.com/qqdog1/note/blob/main/aws_lambda_java/l2l/pom.xml  

### 2. 建立兩個lambda function  
分別建立兩個lambda function, ack & caller  
啟動method name記得要改到對應的class上  
測試ack要可用  
caller還不行  

### 3. 設定環境變數  
caller有毒一個叫CALL_FUNCTION的環境變數  
設定這個環境變數為ack lambda function name就可以  
這一版不用塞arn什麼的  

### 4. 設定IAM權限  
最後要給caller的lambda executor一個權限  
到IAM -> Roles  
幫這個角色增加Lambda -> InvokeFunction權限  

測試  

