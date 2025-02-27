## Description
Practice these steps to prepare for midterm

## Update machines
- yum update
- Create Web Server
- yum install -y httpd
- firewall-cmd --permanent --add-port=80/tcp
- firewall-cmd --reload
- firewall-cmd --query-port=80/tcp
- systemctl start httpd
- systemctl enable httpd
- systemctl status httpd

## Install lynx browser
- yum install epel-release
- yum install lynx

## Test Page
- curl "http://[WEBSRV_IP]" | grep "Test Page"

## Make a new page
- cd /var/www/html
- vi index.html
- Basic HTML
>     <HTML>
>       <head>
>         <title>
>           Title goes here
>         </title>
>       </head>
>       <body>
>         stuff goes here
>       </body>
>     </html>

## Change HTTP port (DO NOT DO UNLESS ASKED)
- vi /etc/httpd/conf/httpd.conf
- systemctl start httpd
- systemctl restart httpd
- firewall-cmd --add-port=80/tcp --permanent
- firewall-cmd --reload

## CA setup
- mkdir -p /root/ca
- cd /root/ca
- openssl genrsa -out ca.key 2048
- openssl req -new -x509 -key ca.key -out cacert.pem

## Web server
- cd root
- openssl genrsa -out websrv.key 2048
- openssl req -new -key websrv.key -out websrv.csr
- scp websrv.csr root@[CA_IP]:/root/ca/

## CA
- openssl x509 -req -in websrv.csr -CA cacert.pem -CAkey ca.key -CAcreateserial -out websrv.crt
- scp websrv.crt root@[WEBSRV_IP]:/root/

## Web HTTPS
- dnf install mod_ssl
- cp websrv.crt /etc/pki/tls/certs
- cp websrv.key /etc/pki/tls/private/
- vi /etc/httpd/conf.d/ssl.conf
- SSLCertificateFile /etc/pki/tls/certs/websrv.crt
- SSLCertificateKeyFile /etc/pki/tls/private/websrv.key
- firewall-cmd --permanent --add-service=https
- firewall-cmd --reload
- systemctl restart httpd