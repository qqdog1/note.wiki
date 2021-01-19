#### 1. python code  
#### 2. zip  
#### 3. 設定lambda環境變數  
#### 4. 設定API gateway  
#### 5. LINE bot webhook  
---
### 1. python code  
pip install line-bot-sdk -t .  
安裝line bot sdk 到主資料夾  
直接放資料夾的目的是等等package就會一起包  
上lambda要用    
https://github.com/qqdog1/note/blob/main/aws_lambda_java/lp/main.py  

### 2. zip
整個project zip起來直接上傳到lambda  
設定好啟動function  

### 3. 設定lambda環境變數  
範例中用到CHANNEL_ACCESS_TOKEN & CHANNEL_SECRET  
從LINE Developers拿到token and secret設定到lambda環境變數  

### 4. 設定API gateway  
設定一個api gateway trigger lambda function  

### 5. LINE bot webhook  
設定LINE bot webhook  
綁到api gateway的網址  

發個訊息試試看  
應該拿到echo