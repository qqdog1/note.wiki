**注意:本篇練習最後是失敗的，service並不穩定**  

步驟大致如下，順序沒有一定  

#### 1. 建立一個lambda function  
#### 2. 設定api-gateway trigger lambda function  
#### 3. 設定及查看cloudwatch  
#### 4. 部屬自己寫的java code為lambda function  
#### 5. 設定及讀取lambda環境變數
#### 6. 設定line messaging api webhook到api gateway  
------------

### 1. 建立一個lambda function  
https://docs.aws.amazon.com/lex/latest/dg/gs-bp-create-lambda-function.html  
依照文件建立一個lambda function  
會要建立一個新的executor或是選用現存的executor  
測試看log  

### 2. 設定api-gateway trigger lambda function  
直接用畫面建立一個trigger  
選api gateway  
設定好馬上就work了  
可以在點進去api gateway的設定  
針對這個api看要開GET POST還是什麼的  
最重要是改完要按**Deploy API**才會生效  
  
### 3. 設定及查看cloudwatch  
查看lambda function -> permissions -> Resource summary -> By action or By resource  
必須要有在 Allow: arn:aws:logs:*:xxx:log-group:\* 下可以logs:CreateLogGroup  
log group內要可以logs:CreateLogStream  
log stream內要可以logs:PutLogEvents  
如下圖  
![](https://github.com/qqdog1/note/blob/main/aws_lambda_java/1609145332167.jpg)  

若沒權限請至IAM設定  
IAM -> Roles -> 選到上面設定的executor  
設定權限  

### 4. 部屬自己寫的java code為lambda function  
在自己電腦編輯  
範例程式如下  
https://github.com/qqdog1/note/blob/main/aws_lambda_java/BotEntry.java  
pom如下，可能因為版本異動不一樣  
https://github.com/qqdog1/note/blob/main/aws_lambda_java/pom.xml  
mvn package  
把build好的jar upload上去aws  

edit handler -> name.qd.lambdaTest.BotEntry::handleRequest  

### 5. 設定及讀取lambda環境變數  
edit Environment variables  
add CHANNEL_ACCESS_TOKEN 輸入line message api提供的token  
執行下面第6步前可以先亂打  
跑看看測試  

上面做完  
要可以執行lambda且在cloudwatch看的到log  
確定都可以再繼續下面最後步驟  

### 6. 設定line messaging api webhook到api gateway  
到Line Developers申請帳號  
create new Providers, type為messaging api  
產生Channel access token貼到上面lambda環境變數裡  
Auto-reply messages右邊有一個Edit點下去  
設定成聊天機器人  
Webhook URL 貼上api gateway的位置  

掃QRcode或是用ID加入這個linebot  
送訊息看看  

----------------------
結果是失敗的  
自行家幾行log會發現程式都有順利執行  
但就是沒有回覆  
但將程式改成送reply前，叫lineMessagingClient做些事情  
例如加入下面程式碼  
lineMessagingClient.getBotInfo().get().getBasicId()  
https://github.com/qqdog1/note/blob/main/aws_lambda_java/BotEntry2.java  
BOT會有機會順利運作  
目前原因不明 未解  

