https://www.youtube.com/watch?v=1cn-HnG_yns  
https://www.youtube.com/watch?v=L4WWQzOBNIg  

1. install rust  
https://www.rust-lang.org/tools/install  

2. install solana  
https://docs.solana.com/cli/install-solana-cli-tools

3. install spl-token  
cargo install spl-token-cli  
會發現還需要安裝c++ build tools  



* 匯入已存在address  
https://stackoverflow.com/questions/69245982/import-phantom-wallet-private-key-into-solana-cli  
solana-keygen recover 'prompt://?key=0/0' -o <file.json>  

* Naming token  
要去下列solana官方專案發一個PR  
https://github.com/solana-labs/token-list  

follow官網文件  

其他一些安全機制之後研究  
例如 關掉mint關掉burn  
轉幣的時候--allow-unfunded-xxx實驗
