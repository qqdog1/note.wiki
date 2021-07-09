### 1. 安裝Geth  
https://geth.ethereum.org/downloads/  
安裝後建立一個工作資料夾  
下列行為都到那個資料夾底下執行  
### 2. Create address  
有address跳過  
<pre><code>geth --datadir . account new</code></pre>  
密碼可空白skip  
輸入後會看到類似下列訊息  
<pre><code>INFO [10–23|19:41:25.141] Maximum peer count ETH=25 LES=0 total=25  
Your new account is locked with a password. Please give a password. Do not forget this password.  
Passphrase:  
Repeat passphrase:  
Address: {0x190E3Ec90C83388D27467C148eDf2Ad14bE7f4bB}</code></pre>  
### 3. Create genesis.json file
<pre><code>{
 "config": {
 "chainId": 1907,
 "homesteadBlock": 0,
 "eip150Block": 0,
 "eip155Block": 0,
 "eip158Block": 0
 },
 "difficulty": "10",
 "gasLimit": "2100000",
 "alloc": {},
 "coinbase": "0x190E3Ec90C83388D27467C148eDf2Ad14bE7f4bB"
}</code></pre>  
### 4. init  
<pre><code>geth --datadir . init ./genesis.json</code></pre>  
若是要在testnet上執行  
<pre><code>geth --ropsten --datadir . init ./genesis.json</code></pre>  
目前只試過ropsten  
其他環境應該一樣直接輸入  
### 5. run node
<pre><code>>geth --http --http.api eth,net,web3,personal,web3 --http.addr 127.0.0.1 --http.port 8545 --syncmode light --datadir . --rpc.allow-unprotected-txs --allow-insecure-unlock console</code></pre>
for ropsten
<pre><code>>geth --ropsten --http --http.api eth,net,web3,personal,web3 --http.addr 127.0.0.1 --http.port 8545 --syncmode light --datadir . --rpc.allow-unprotected-txs --allow-insecure-unlock console</code></pre>
### 6. import account(失敗)  
若已經有address  
不需要執行2,3,4步驟    
將pkey存到一個檔案  
<pre><code>geth --datadir . import account ./abc.txt</code></pre>  
測試環境記得  
<pre><code>geth --ropsten --datadir . import account ./abc.txt</code></pre>  
### 7. light mode
<pre><code>geth --syncmode light</code></pre>  