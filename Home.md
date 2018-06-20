Welcome to the jenkins wiki!

1.maven打包

http://tany@192.168.2.254:8888/r/IOT.git  */dev

pom.xml clean package -D maven.test.skip=true

target/iot.war  http://10.252.252.250:8787

2.发布静态文件: 

cp -rf html/* /home/tany/www/szboss-tan

sed -i 's/file.fise-wi.com:8589/192.168.2.48:8080/g' /home/tany/www/szboss-tan/js/Util.js

#!/usr/bin/expect
set timeout 30
set host "xiaoyutest.fise-wi.com"
set username "fise"
set password "Fise2017"
set src_file  "src/main/webapp/html/*"
set dest_file "/home/fise/www/xiaoyu"
spawn bash -c "scp -r $src_file $username@$host:$dest_file"
expect {
 "(yes/no)?"
  {
  	send "yes\n"
  	expect "*assword:" { send "$password\n"}
  }
 "*assword:"
  {
     	send "$password\n"
  }
}
expect "100%"
expect eof

http://localhost:8080/managesvr/heartbeat/check/abc

url:
http://localhost:8080/managesvr/
http://localhost:8080/xiaoyusvr/

参数:
FISE-UA
FISE-AccessToken


