因為AWS及LINE Developers UI經常改版  
下列文件僅列出步驟不截圖  
大致方向正確就可以完成  
依照圖片一步一步反而讓這筆記在上述服務改版後就沒用  

## 原定練習計畫
利用java+ lambda + dynamoDB 建一個linebot  
主要是為了體驗lambda  

### 原定架構
line messaging api <-> api-gateway <-> lambda <-> dynamoDB

### 實作練習
在本機測試lambda(java) function  
[linebot + lambda(java) 實作簡單echo service](https://github.com/qqdog1/aws-note/wiki/Linebot-&-AWS-lambda-&-Java)  
[lambda(java) call another lambda](https://github.com/qqdog1/note/wiki/Lambda-call-Lambda---java)   
[lambda(java) + dynamoDB](https://github.com/qqdog1/note/wiki/Lambda-call-DynamoDB-java)    
lambda(java) -> dynamoDB 設定connection keep alive  
Java封裝程式大小超過10MB要放到lambda上必須走S3解法  

### 測試結果
在line上發送訊息後會應極慢，多數情況根本沒echo

----------
## 修改後練習計畫1  
依上述方式建立完的linebot會掉訊息  
可能是因為建立linebot service的instance的時間太長?  
或是跟lambda的執行生命週期有關  
決定先把linebot service移到ec2上  
但為了練習lambda所以字串加工這段留在lambda  

### 修改後架構  
line messaging api <-> ec2 <-> lambda <-> dynamoDB  

### 實作練習  
[在ec2上建立linebot server - java](https://github.com/qqdog1/note/wiki/Linebot-&-ec2---java)  
[ec2 call lambda - java](https://github.com/qqdog1/note/wiki/EC2-invoke-lambda-function---java)  

### 遭遇問題  
ec2上的web server沒有憑證  
line要設定webhook一定要接https  

### 解決方式  
ec2上架nginx server申請憑證掛上去  
or  
load balance + ec2 + ACM  
但不管上述哪個方法都要申請一個domain  
新解法還沒試 open ssl + nginx  

最後workaround直接用api-gateway接ec2  
但會出現linebot解訊息掉header  
解法直接用pure spring boot + linebot sdk  
自己解訊息不管header硬做  

------------
## 修改後練習計畫2  
後來花了一些時間學python  
使用python建了一個 linebot on lambda  
竟然完全沒問題  
預計再改回原來架構  
但語言改成python  

### 練習架構  
維持最開始的架構  
line messaging api <-> api-gateway <-> lambda <-> dynamoDB

### 實作練習  
[在本機測試lambda(python) function](https://github.com/qqdog1/note/wiki/run-lambda-locally---python)  
[linebot + lambda(python) 實作簡單echo service](https://github.com/qqdog1/note/wiki/Linebot-&-AWS-lambda-&-Python)  
[lambda(python) call another lambda](https://github.com/qqdog1/note/wiki/Lambda-call-Lambda---python)  
[lambda(python) + dynamoDB](https://github.com/qqdog1/note/wiki/Lambda-call-DynamoDB-python)  
lambda(python) -> dynamoDB 設定connection keep alive  
Python封裝程式大小超過10MB要上lambda必須走S3解法  
[lamdba deploy(SAM)](https://github.com/qqdog1/note/wiki/lambda-deploy-using-AWS-SAM-CLI)  
lambda deploy from github actions  
[lambda deploy using aws code pipeline](https://github.com/qqdog1/note/wiki/lambda-deploy-using-aws-code-pipeline)

------------
### 其他想試的  
github -> aws codeDeploy -> ec2  
github -> aws codeDeploy -> lambda  
自己控的話可以試aws cli deploy  
讀更多dynamoDB的設計和用法  
dynamoDB與lambda間的connection說可以設定成keep alive  
