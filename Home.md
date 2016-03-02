PHP CURL 相关知识

一、	HTTPS证书

   最近项目遇到HTTPS证书转化，由于php中curl不支持pfx证书格式，需要将其转
pem格式，如下为命令

生成证书：openssl pkcs12 -in test.pfx -clcerts -nokeys -out cert.pem

生成密钥：openssl pkcs12 -in test.pfx -nocerts -out key.pem 

去掉RSA:  openssl rsa -in key.pem -out newkey.pem


二、发送HTTPS请求的时候证书和key需要成对出现，如下为HTTPS请求时必要的参数设置：

curl_setopt($ci, CURLOPT_SSL_VERIFYPEER, false);

curl_setopt($ci, CURLOPT_SSLVERSION, 3);

curl_setopt($ci,CURLOPT_SSLCERTTYPE,'PEM');

curl_setopt($ci,CURLOPT_SSLCERT, '证书存放地址');

curl_setopt($ci,CURLOPT_SSLKEYTYPE,'PEM');

curl_setopt($ci,CURLOPT_SSLKEY, '密钥存放地址');


