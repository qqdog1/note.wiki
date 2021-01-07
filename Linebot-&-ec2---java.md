#### 1. 用linebot spring sdk實作
#### 2. deploy to ec2(申請一個KEY)
#### 3. 設定line messaging api webhook發現只能用https(heroku無此問題直接可用)  
#### 4. ec2設定https
#### 5. bad practice, work around直接用api gateway接ec2  
#### 6. 發現ec2收到line webhook來的訊息少了header  
#### 7. 改用pure spring boot + linebot sdk自己接訊息避開header檢查  
-----------------------------