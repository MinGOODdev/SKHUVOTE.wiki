## JDK 8 설치
1. sudo add-apt-repository ppa:webupd8team/java 
2. sudo apt-get update
3. sudo apt-get install oracle-java8-installer

* URL: https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-get-on-ubuntu-16-04

***

## Tomcat 8 설치
1. sudo apt-get update
2. sudo apt-get install tomcat8

* URL: https://linode.com/docs/development/frameworks/apache-tomcat-on-ubuntu-16-04/

***

## Ubuntu 권한 설정
* sudo chmod -R 755 /var/lib/tomcat8
* sudo chown -R ubuntu(id이다.) /var/lib/tomcat8
* -R의 의미 : 파일과 그 디렉토리의 아래까지 모두 바꾼다.

***

## UNIX & UNIX 계통 명령어
1. chmod (change mode) : 파일들이나 디렉터리의 파일 시스템 모드들을 변경한다.
2. chown (change the owner of a file) : 파일의 소유권을 바꾸기 위해서 사용된다. 이것은 오직 슈퍼 사용자만이 실행할 수 있다.
3. sudo service tomcat8 restart