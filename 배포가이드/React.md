# React + Vite + PM2 + Nginx + Let's Encrypt (HTTPS) 배포 가이드 (앱 이름: aissue)

이 가이드는 React + Vite 프로젝트를 빌드하고, PM2로 Node.js 애플리케이션(`serve` 사용, 앱 이름: `aissue`)을 실행하며, Nginx를 리버스 프록시로 설정(설정 파일명: `aissue`)하고, Certbot (Let's Encrypt)을 사용하여 `aissue.gensapps.io` 도메인에 HTTPS를 적용하는 전체 과정을 안내합니다.

**사전 준비:**

- Node.js, npm 설치 완료
- React + Vite 프로젝트 준비 완료
- Ubuntu 서버 및 sudo 권한
- 서버 IP 주소로 연결된 도메인: `aissue.gensapps.io`

---

## 1단계: React + Vite 프로젝트 빌드

프로젝트 루트 디렉토리에서 다음 명령어를 실행하여 `dist` 폴더에 빌드 결과물을 생성합니다.

```bash
npm run build
```

---

## 2단계: PM2 및 `serve` 전역 설치

애플리케이션을 실행하고 관리하기 위한 PM2와 정적 파일 서빙을 위한 `serve`를 설치합니다.

```bash
sudo npm install -g pm2 serve
```

---

## 3단계: PM2로 애플리케이션 실행 (앱 이름: aissue)

빌드된 `dist` 폴더의 내용을 `serve`를 이용해 PM2로 실행합니다. (직접 명령어로 실행)

```bash
# 새롭게 시작 (앱 이름: aissue, 포트: 3000)
pm2 start serve -n aissue -- dist -s -l 3000
```

---

## 4단계: Nginx 설치

웹 서버로 사용할 Nginx를 설치합니다.

```bash
sudo apt update
sudo apt install nginx -
```

---

## 5단계: Nginx 리버스 프록시 설정 (HTTP, 설정 파일명: aissue)

Nginx가 `aissue.gensapps.io` 도메인의 80번 포트로 들어오는 요청을 내부 3000번 포트(PM2로 실행 중인 앱)로 전달하도록 설정합니다.

1. **Nginx 설정 파일 생성:** (파일명: `aissue`)
    
    ```bash
    sudo nano /etc/nginx/sites-available/aissue
    ```
    
2. **설정 파일 내용 작성:**
    
    ```
    server {
        listen 80;
        listen [::]:80;
    
        server_name aissue.gensapps.io;
    
        location / {
            proxy_pass <http://localhost:3000>; # PM2 앱이 실행 중인 포트
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_cache_bypass $http_upgrade;
        }
    }
    ```
    
3. **기본 Nginx 설정 삭제:**
다른 설정과의 충돌을 방지하기 위해 사용하지 않는 기본 `default` Nginx 설정을 삭제합니다. (이미 삭제했거나 파일이 없다면 이 단계는 건너뛰어도 됩니다.)
    
    ```bash
    sudo rm /etc/nginx/sites-enabled/default
    ```
    
4. **새 설정 파일 활성화 (심볼릭 링크 생성):**
    
    ```bash
    sudo ln -s /etc/nginx/sites-available/aissue /etc/nginx/sites-enabled/aissue
    ```
    
5. **Nginx 설정 테스트 및 재시작:**
    
    ```bash
    sudo nginx -t
    sudo systemctl restart nginx
    ```
    

---

## 6단계: 방화벽 설정 (UFW)

Nginx가 HTTP(80) 및 HTTPS(443) 트래픽을 수신할 수 있도록 방화벽을 설정합니다.

```bash
sudo ufw allow 'Nginx Full' # HTTP (80) 및 HTTPS (443) 포트 모두 허용
sudo ufw enable # 방화벽이 비활성화 상태라면 활성화 (이미 활성화 상태면 생략)
sudo ufw status # 상태 확인
```

---

## 7단계: Certbot 설치 (Let's Encrypt 용)

HTTPS를 위한 SSL 인증서를 발급받고 관리하기 위해 Certbot과 Nginx용 플러그인을 설치합니다.

```bash
sudo apt install certbot python3-certbot-nginx -y
```

---

## 8단계: Certbot으로 SSL 인증서 발급 및 Nginx 자동 설정

Certbot을 실행하여 `aissue.gensapps.io` 도메인에 대한 SSL 인증서를 발급받고 Nginx 설정을 자동으로 HTTPS용으로 업데이트합니다. Certbot은 `/etc/nginx/sites-available/aissue` 파일을 수정합니다.

```bash
sudo certbot --nginx -d aissue.gensapps.io
```

- 실행 중 이메일 주소 입력 (인증서 만료 알림용) 및 서비스 약관 동의(A) 과정이 나타납니다.
- 일반적으로 Certbot은 HTTP 요청을 HTTPS로 자동 리디렉션하도록 설정을 구성합니다. (별도의 질문이 없을 수 있음)

Certbot 실행이 성공하면 다음과 유사한 메시지가 출력됩니다:
`Congratulations! You have successfully enabled HTTPS on <https://aissue.gensapps.io`>

---

## 9단계: Nginx 설정 확인 (HTTPS 적용됨, 설정 파일명: aissue)

Certbot이 `/etc/nginx/sites-available/aissue` 파일을 자동으로 수정하여 HTTPS 설정을 추가합니다. 파일 내용은 다음과 유사하게 변경됩니다.

```
server {
    listen 80;
    listen [::]:80;

    server_name aissue.gensapps.io;

    # HTTP로 접속 시 HTTPS로 리디렉션하는 부분 (Certbot에 의해 추가/수정됨)
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;

    server_name aissue.gensapps.io;

    ssl_certificate /etc/letsencrypt/live/aissue.gensapps.io/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/aissue.gensapps.io/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location / {
        proxy_pass <http://localhost:3000>; # PM2 앱이 실행 중인 포트
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

- **참고:** Certbot이 생성하는 Nginx 설정은 버전에 따라 약간의 차이가 있을 수 있습니다. Certbot 실행 후 `/etc/nginx/sites-available/aissue` 파일을 직접 확인하는 것이 가장 정확합니다.

**Nginx 설정 테스트 및 변경사항 적용:**

```bash
sudo nginx -t
sudo systemctl reload nginx # 설정만 다시 로드 (restart보다 부드러움)
```

이제 `https://aissue.gensapps.io`로 접속하면 HTTPS로 안전하게 연결됩니다.

---

## 10단계: Certbot 자동 갱신 확인

Let's Encrypt 인증서는 90일마다 갱신해야 하며, Certbot은 자동으로 갱신을 시도합니다. 자동 갱신 설정을 테스트합니다 (실제 갱신은 하지 않음).

```bash
sudo certbot renew --dry-run
```

"Congratulations, all renewals succeeded." 또는 유사한 성공 메시지가 표시되면 정상입니다.

---

이것으로 모든 과정이 완료되었습니다.