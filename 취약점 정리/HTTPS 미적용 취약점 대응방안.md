# 1. 일반적인 경우

일반적인 경우(80번 포트 HTTP, 443 포트 HTTPS)의 대응방안이다.

대응방안 출처 : Gemini

표준 포트(HTTP `80`, HTTPS `443`) 환경에서 HTTP 접근을 HTTPS로 강제 리다이렉트할 때 수정해야 하는 **OS별 설정 파일 경로와 적용 코드**입니다.

---

### 1. Nginx 설정 파일 경로 및 적용 방법

**주요 설정 파일 경로**

* **Ubuntu / Debian 계열:**
* `/etc/nginx/sites-available/default` (또는 별도 생성한 `도메인.conf`)
* `/etc/nginx/conf.d/*.conf`


* **CentOS / RHEL / Rocky Linux 계열:**
* `/etc/nginx/conf.d/default.conf` (또는 별도 생성한 `.conf` 파일)
* `/etc/nginx/nginx.conf` (메인 파일에 직접 `server` 블록을 작성한 경우)



**정확한 파일 찾기:**

```bash
grep -rn "listen 80" /etc/nginx/

```

**수정 코드 (80번 포트 server 블록 교체 + 443번 포트 HSTS 추가):**

```nginx
# 1) HTTP(80) -> HTTPS(443) 강제 리다이렉트
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://$host$request_uri;
}

# 2) 기존 HTTPS(443) 블록 내부에 HSTS 헤더 추가 (권장)
server {
    listen 443 ssl;
    server_name example.com www.example.com;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    # ... 기존 SSL 인증서 및 location 설정 유지 ...
}

```

**문법 검사 및 반영:**

```bash
sudo nginx -t && sudo systemctl reload nginx

```

---

### 2. Apache 설정 파일 경로 및 적용 방법

**주요 설정 파일 경로**

* **Ubuntu / Debian 계열 (`apache2`):**
* HTTP 설정: `/etc/apache2/sites-available/000-default.conf` (또는 `도메인.conf`)
* HTTPS 설정: `/etc/apache2/sites-available/default-ssl.conf` (또는 `도메인-le-ssl.conf`)
* 포트 리슨 설정: `/etc/apache2/ports.conf` (`Listen 80` 정의됨)


* **CentOS / RHEL / Rocky Linux 계열 (`httpd`):**
* HTTP 설정: `/etc/httpd/conf/httpd.conf` 또는 `/etc/httpd/conf.d/vhost.conf`
* HTTPS 설정: `/etc/httpd/conf.d/ssl.conf`



**정확한 파일 찾기:**

```bash
# Ubuntu / Debian
grep -rn "VirtualHost \*:80" /etc/apache2/

# CentOS / RHEL
grep -rn "VirtualHost \*:80" /etc/httpd/

```

**수정 코드 (80번 포트 VirtualHost 교체 + 443번 포트 HSTS 추가):**

```apache
# 1) HTTP(80) -> HTTPS(443) 강제 리다이렉트
<VirtualHost *:80>
    ServerName example.com
    ServerAlias www.example.com

    Redirect permanent / https://example.com/
</VirtualHost>

# 2) 기존 HTTPS(443) 블록 내부에 HSTS 헤더 추가 (권장)
<VirtualHost *:443>
    ServerName example.com
    ServerAlias www.example.com

    Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
    # ... 기존 SSL 인증서 및 DocumentRoot 설정 유지 ...
</VirtualHost>

```

*(참고: Apache에서 `Header` 지시어를 사용하려면 `headers` 모듈이 활성화되어 있어야 합니다. Ubuntu/Debian 계열에서는 `sudo a2enmod headers` 명령으로 활성화할 수 있습니다.)*

**문법 검사 및 반영:**

```bash
# Ubuntu / Debian
sudo apache2ctl configtest && sudo systemctl reload apache2

# CentOS / RHEL
sudo apachectl configtest && sudo systemctl reload httpd

```

---

### 적용 결과 확인

터미널에서 아래 명령어를 실행해 `301 Moved Permanently`와 `Location: https://...` 헤더가 출력되면 정상 적용된 것입니다.

```bash
curl -I http://example.com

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
