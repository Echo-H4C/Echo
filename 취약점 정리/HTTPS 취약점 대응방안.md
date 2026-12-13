# 1. 일반적인 경우

일반적인 경우(80번 포트 HTTP, 443 포트 HTTPS)의 대응방안이다.

일반적인 표준 포트 환경(HTTP `80`, HTTPS `443`)에서 사용자가 HTTP로 접근했을 때 자동으로 HTTPS로 전환되도록 하려면, **웹 서버 설정에서 301/308 리다이렉트**를 걸어주는 것이 가장 보편적이고 표준적인 조치입니다.

---

### 1. 웹 서버 리다이렉트 설정 (가장 일반적)

기존 HTTP(80번 포트) 가상 호스트 설정에서 모든 요청을 HTTPS(443번 포트) URL로 돌려보내도록 설정합니다.

**Nginx**

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://$host$request_uri;
}

```

*적용 명령어:* `sudo nginx -t && sudo systemctl reload nginx`

**Apache (`mod_alias` 사용 - 권장)**

```apache
<VirtualHost *:80>
    ServerName example.com
    ServerAlias www.example.com

    Redirect permanent / https://example.com/
</VirtualHost>

```

*(참고: `.htaccess` 파일이나 조건부 분기가 필요한 경우 `RewriteEngine On` / `RewriteRule`을 사용하기도 합니다.)*
*적용 명령어:* `sudo apachectl configtest && sudo systemctl reload apache2` (CentOS/RHEL 계열은 `httpd`)

---

### 2. 클라우드 / 네트워크 장비 단에서 처리

웹 서버 앞단에 로드밸런서나 CDN이 위치한다면 인프라 설정에서 클릭 몇 번으로 처리할 수 있어 실무에서 많이 쓰입니다.

* **AWS ALB (Application Load Balancer):**
`HTTP:80` 리스너 규칙 편집 → 기존 전달(Forward) 작업을 삭제하고 **리디렉션(Redirect) 대상: HTTPS, 포트: 443, 상태 코드: HTTP_301**로 설정합니다.
* **Cloudflare:**
대시보드 접속 → **SSL/TLS > Edge Certificates** → **Always Use HTTPS** 옵션을 켭니다.

---

### 3. HSTS 헤더 추가 (보안 강화)

리다이렉트 설정과 함께 HTTPS 응답 헤더에 HSTS(HTTP Strict Transport Security)를 추가하는 것이 보안 점검의 표준 권고사항입니다. 한 번이라도 HTTPS로 접속한 브라우저는 지정된 기간(`max-age`) 동안 사용자가 `http://`를 입력해도 서버에 요청을 보내기 전에 브라우저 스스로 `https://`로 변환하여 접속합니다.

* **Nginx (443 server 블록 내부에 추가):**
```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

```


* **Apache (443 VirtualHost 블록 내부에 추가):**
```apache
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"

```



---

### 정상 적용 확인 방법

터미널에서 `curl -I http://도메인`을 입력했을 때 다음과 같이 **301(또는 308)** 응답 코드와 **https://** 로 시작하는 `Location` 헤더가 반환되면 정상적으로 조치된 것입니다.

```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/

```

# 2. 특수한 경우

이 케이스는 웹 서비스를 HTTP는 8010 포트, HTTPS는 8443 포트에서 운영되는 경우의 조치 방법이다.

웹 서비스는 HTTP 포트와 HTTPS 포트를 동시에 열고 운영하면 안된다. 왜냐하면, HTTP와 HTTPS를 동시에 사용 가능하다면 HTTPS 암호화 통신을 적용한 의미가 없어지기 때문이다.

대응방안은 8010 포트를 비활성화하거나, 8010 포트로 접근하였을 때 8443 포트로 리다이렉트 되도록 하여 HTTP로는 웹 서비스 사용이 불가하도록 하여야 한다.

일반적인 방법으로는 HSTS를 적용하는 방법도 있는데 이 방법은 이 케이스에는 적합하지 않다. 일반적인 경우인 HTTP는 80 포트, HTTPS는 443 포트를 사용하는 경우에는 HSTS 적용을 하면 되지만,

이와 같은 방법으로 서비스를 운영하는 경우 사용자가 8010 포트로 접근했을 때 자동으로 HTTPS 전환이 되지 않거나, 접속 장애가 발생할 수 있기 때문이다.

그래서 HSTS 를 적용하기 보다는 아래와 같은 방법을 적용하여 조치한다.

(대응방안 출처 : Gemini)

OS 배포판(Ubuntu/Debian 계열인지, CentOS/RHEL 계열인지)이나 설치 방식에 따라 설정 파일 위치가 조금씩 다릅니다. 각 웹 서버에서 **현재 `8010` 포트를 열고 있는 설정 파일**을 찾아 수정해야 합니다.

---

### 1. Nginx 설정 파일 위치 및 수정 방법

Nginx는 보통 메인 설정 파일에서 하위 설정 디렉터리를 `include` 하는 구조로 되어 있습니다.

**주요 설정 파일 경로**

* **Ubuntu / Debian 계열:**
* `/etc/nginx/sites-available/default` (또는 서비스명.conf)
* `/etc/nginx/conf.d/*.conf`


* **CentOS / RHEL / Rocky Linux 계열:**
* `/etc/nginx/conf.d/default.conf` (또는 별도 생성한 `.conf` 파일)
* `/etc/nginx/nginx.conf` (직접 `server` 블록을 작성한 경우)



**정확한 파일 위치 찾기 (터미널 명령어)**
서버에 접속해 아래 명령어를 실행하면 `8010` 포트가 설정된 파일 경로를 바로 찾을 수 있습니다.

```bash
grep -rn "8010" /etc/nginx/

```

**수정 및 적용**

1. 찾아낸 파일에서 `listen 8010;`이 들어있는 `server { ... }` 블록을 찾아 기존 내부 설정을 지우고 리다이렉트 코드로 교체합니다. (기존 `8443` `server` 블록은 그대로 둡니다.)
```nginx
server {
    listen 8010;
    server_name 도메인_또는_IP;
    return 301 https://$host:8443$request_uri;
}

```


2. 문법 오류 확인 및 반영:
```bash
sudo nginx -t && sudo systemctl reload nginx

```


*적용 확인:* `syntax is ok` 및 `test is successful` 메시지가 출력되고, `curl -I http://도메인:8010` 실행 시 `301 Moved Permanently`가 반환되면 정상 적용된 것입니다.

---

### 2. Apache 설정 파일 위치 및 수정 방법

Apache 역시 OS 계열에 따라 설정 디렉터리 구조와 서비스 이름이 다릅니다.

**주요 설정 파일 경로**

* **Ubuntu / Debian 계열 (`apache2`):**
* `/etc/apache2/sites-available/000-default.conf` (또는 서비스명.conf)
* 포트 리슨 설정: `/etc/apache2/ports.conf` (`Listen 8010`이 정의되어 있음)


* **CentOS / RHEL / Rocky Linux 계열 (`httpd`):**
* `/etc/httpd/conf/httpd.conf`
* `/etc/httpd/conf.d/*.conf` (예: `ssl.conf`, `vhost.conf` 등)



**정확한 파일 위치 찾기 (터미널 명령어)**
아래 명령어로 `8010` 포트가 포함된 설정 파일을 검색합니다.

```bash
# Ubuntu / Debian
grep -rn "8010" /etc/apache2/

# CentOS / RHEL
grep -rn "8010" /etc/httpd/

```

**수정 및 적용**

1. 검색된 파일 중 `<VirtualHost *:8010>` 블록을 찾아 내부 내용을 리다이렉트 설정으로 변경합니다. (`Listen 8010` 구문은 지우지 말고 유지해야 8010으로 들어오는 요청을 받아 리다이렉트할 수 있습니다.)
```apache
<VirtualHost *:8010>
    ServerName example.com
    Redirect permanent / https://example.com:8443/
</VirtualHost>

```


2. 문법 오류 확인 및 반영:
```bash
# Ubuntu / Debian
sudo apache2ctl configtest && sudo systemctl reload apache2

# CentOS / RHEL
sudo apachectl configtest && sudo systemctl reload httpd

```


*적용 확인:* `Syntax OK`가 출력된 후 브라우저에서 `http://도메인:8010`으로 접속했을 때 주소창이 `https://도메인:8443`으로 자동 전환되는지 확인합니다.

### 주의사항 (HSTS 설정 시)

만약 동일 도메인의 기본 443 포트로 다른 웹서비스를 함께 운영 중이라면, 8443 포트 응답에 HSTS 헤더를 적용할 때 주의해야 합니다. HSTS는 포트 구분 없이 도메인 전체에 적용되므로, 다른 포트에서 HTTP로 운영 중인 서비스까지 접속이 차단될 수 있습니다.

어떤 웹 서버(Nginx, Apache, Tomcat 등)를 사용 중이신지, 또는 보안 점검 대응 목적인지 알려주시면 해당 환경에 딱 맞는 설정 코드로 정리해 드릴 수 있습니다.
