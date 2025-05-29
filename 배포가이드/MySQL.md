## Ubuntu 서버 MySQL 설치, 설정 및 사용 가이드

이 문서는 Ubuntu 서버에 MySQL을 설치하고, 원격 접속 및 사용자 설정을 진행한 후, 클라이언트에서 접속하여 초기 데이터를 적용하는 전체 과정을 안내합니다.

### 1. 기존 MySQL 완전 제거

- MySQL 서비스 중지:
    
    ```bash
    sudo systemctl stop mysql
    ```
    
- MySQL 관련 패키지 및 설정 완전 삭제:
    
    ```bash
    sudo apt purge mysql-server mysql-client mysql-common mysql-server-core-* mysql-client-core-* -y
    ```
    
- 잔여 디렉토리 삭제:
    
    ```bash
    sudo rm -rf /etc/mysql /var/lib/mysql /var/log/mysql /var/run/mysqld
    ```
    
- 불필요_의존성_제거_및_캐시_정리:
    
    ```bash
    sudo apt autoremove -y; sudo apt autoclean
    ```
    

### 2. MySQL 서버 신규 설치

- 패키지 목록 업데이트:
    
    ```bash
    sudo apt update
    ```
    
- MySQL 서버 설치:
    
    ```bash
    sudo apt install mysql-server -y
    ```
    
- 서비스 상태 확인
    
    ```bash
    sudo systemctl status mysql
    ```
    

### 3. MySQL 기본 보안 설정

- 보안 설정 스크립트 실행:
    
    ```bash
    sudo mysql_secure_installation
    ```
    

### 4. MySQL 원격 접속 및 데이터베이스/사용자 설정

### 4.1. 원격 접속 허용

1. MySQL 설정 파일 편집:
    
    ```bash
    sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
    ```
    
2. 파일 내 `bind-address = 127.0.0.1` 부분을 찾아 다음과 같이 수정 후 저장:
    
    ```
    bind-address = 0.0.0.0
    ```
    
3. MySQL 서비스 재시작:
    
    ```bash
    sudo systemctl restart mysql
    ```
    

### 4.2. 데이터베이스 및 사용자 생성

1. MySQL 루트 사용자로 접속(처음 접속시 비밀번호 없으니 엔터 입력):
    
    ```bash
    sudo mysql -u root -p
    ```
    
2. 다음 SQL 명령어들을 순차적으로 실행:
    
    ```sql
    CREATE DATABASE tablename CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
    CREATE USER 'account'@'%' IDENTIFIED BY 'password';
    GRANT ALL PRIVILEGES ON tablename.* TO 'account'@'%';
    FLUSH PRIVILEGES;
    EXIT;
    ```
    

### 5. 방화벽(UFW) 설정

- MySQL 포트(3306) 허용:
    
    ```bash
    sudo ufw allow 3306/tcp
    ```
    
- 방화벽 상태 확인:
    
    ```bash
    sudo ufw status
    ```
    

### 6. 클라이언트 PC에서 MySQL 서버 접속

