# 네이버 클라우드 플랫폼을 사용하여 서버 생성

## 네이버 클라우드 플랫폼 환경설정

### 1.  ACG

- #### 22(ssh), 80(http), 3000(nodejs), 3306(mysql) 적용

### 2. 공인 IP 사용

## Mysql 설치 및 기본 설정

#### 1. sudo apt-get install mysql-server

#### 2. mysql -u root -p 접속 후 비밀번호 입력

#### 3. vi /etc/mysql/mysql.conf.d/mysqld.cnf 에서 bind-address 를 0.0.0.0(모든 ip접근 허용) 설정

#### 4. create database [데이터베이스 이름]; use [데이터베이스 이름];

#### 5. grant all privileges on *.* to 'root'@'%' identified by '비밀번호'; 

#### 6. flush privileges;

#### 7. netstat -ntlp | grep mysqld 로 확인