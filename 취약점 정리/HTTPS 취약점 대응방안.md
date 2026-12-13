# 1. 특수한 경우

이 케이스는 웹 서비스를 HTTP는 8010 포트, HTTPS는 8443 포트에서 운영되는 경우의 조치 방법이다.

웹 서비스는 HTTP 포트와 HTTPS 포트를 동시에 열고 운영하면 안된다. 왜냐하면, HTTP와 HTTPS를 동시에 사용 가능하다면 HTTPS 암호화 통신을 적용한 의미가 없어지기 때문이다.

대응방안은 8010 포트를 비활성화하거나, 8010 포트로 접근하였을 때 8443 포트로 리다이렉트 되도록 하여 HTTP로는 웹 서비스 사용이 불가하도록 하여야 한다.

일반적인 방법으로는 HSTS를 적용하는 방법도 있는데 이 방법은 이 케이스에는 적합하지 않다. 일반적인 경우인 HTTP는 80 포트, HTTPS는 443 포트를 사용하는 경우에는 HSTS 적용을 하면 되지만,

이와 같은 방법으로 서비스를 운영하는 경우 사용자가 8010 포트로 접근했을 때 자동으로 HTTPS 전환이 되지 않거나, 접속 장애가 발생할 수 있기 때문이다.

그래서 HSTS 를 적용하기 보다는 아래와 같은 방법을 적용하여 조치한다.

(대응방안 출처 : Gemini)

비표준 포트(HTTP `8010`, HTTPS `8443`)를 사용 중일 때는 표준 포트(80/443)와 달리 리다이렉트 시 **대상 포트 번호(`:8443`)를 명시**하거나, 보안 목적상 **8010 포트를 차단**하는 것이 핵심입니다.

---

### 1. 웹 서버에서 8010 → 8443 강제 리다이렉트 (접속 유도)

사용자가 `http://도메인:8010`으로 접속했을 때 자동으로 `https://도메인:8443`으로 넘어가게 하려면 리다이렉트 주소 뒤에 반드시 `:8443`을 붙여야 합니다.

**Nginx**

Nginx는 Ubuntu / Debian 계열 운영체제에서는

/etc/nginx/sites-available/default (또는 서비스명.conf)
/etc/nginx/conf.d/*.conf

경로에서 설정을 적용하고,

CentOS/RHEL/Rocky Linux 계열에서는
/etc/nginx/conf.d/default.conf (또는 별도 생성한 .conf 파일)
/etc/nginx/nginx.conf (직접 server 블록을 작성한 경우)

* 정확한 위치 찾기 (터미널 명령어)
서버에 접속해 아래 명령어를 실행하면 8010 포트가 설정된 파일 경로를 바로 찾을 수 있음. (아닐 수도...?)
```
grep -rn "8010" /etc/nginx/
```

```nginx
server {
    listen 8010;
    server_name example.com;
    return 301 https://$host:8443$request_uri;
}

```

*적용 확인:* `sudo nginx -t && sudo systemctl reload nginx` 실행 후 `curl -I http://도메인:8010` 입력 시 `Location: https://도메인:8443/`이 반환되는지 확인합니다.

**Apache**

```apache
<VirtualHost *:8010>
    ServerName example.com
    Redirect permanent / https://example.com:8443/
</VirtualHost>

```

*적용 확인:* `sudo apachectl configtest && sudo systemctl reload apache2` 실행 후 동일한 `curl` 명령어로 리다이렉트 헤더를 확인합니다.

---

### 2. 애플리케이션(WAS) 자체에서 8010 포트 비활성화

Nginx나 Apache 같은 앞단 웹 서버 없이 Spring Boot(Tomcat), Node.js 등이 직접 8010과 8443 포트를 열고 있다면, 설정 파일에서 HTTP 커넥터(8010)를 제거하는 것이 가장 깔끔합니다.

* **Spring Boot (`application.yml` / `properties`):**
기본 서버 포트가 `8443`으로 설정된 상태에서, 별도 Java Config(`TomcatServletWebServerFactory` 등)로 추가해 둔 `8010` HTTP 커넥터 코드를 삭제합니다.
* **Node.js (Express 등):**
`http.createServer(app).listen(8010)` 구문을 제거하고 `https.createServer(options, app).listen(8443)`만 남깁니다.

---

### 3. 방화벽에서 8010 포트 원천 차단 (보안 취약점 점검 대응)

비표준 포트(8010/8443)는 주로 관리자 페이지나 내부 시스템, 개발/스테이징 서버에서 많이 사용됩니다. 이런 환경이거나 취약점 진단(HTTP 평문 통신 허용 지적) 대응 목적이라면 리다이렉트 대신 **8010 포트를 닫아버리는 것**이 가장 확실합니다.

* **UFW (Ubuntu):**
```bash
sudo ufw delete allow 8010/tcp

```


* **Firewalld (CentOS/RHEL):**
```bash
sudo firewall-cmd --permanent --remove-port=8010/tcp
sudo firewall-cmd --reload

```


* **클라우드 보안 그룹 / 방화벽 장비:** 인바운드 규칙에서 TCP `8010` 허용 규칙을 삭제하고 `8443`만 남겨둡니다.

*적용 확인:* 외부에서 `telnet 도메인 8010` 또는 `nc -zv 도메인 8010` 실행 시 연결이 거부되거나 타임아웃이 발생하면 정상 조치된 것입니다.

---

### 주의사항 (HSTS 설정 시)

만약 동일 도메인의 기본 443 포트로 다른 웹서비스를 함께 운영 중이라면, 8443 포트 응답에 HSTS 헤더를 적용할 때 주의해야 합니다. HSTS는 포트 구분 없이 도메인 전체에 적용되므로, 다른 포트에서 HTTP로 운영 중인 서비스까지 접속이 차단될 수 있습니다.

어떤 웹 서버(Nginx, Apache, Tomcat 등)를 사용 중이신지, 또는 보안 점검 대응 목적인지 알려주시면 해당 환경에 딱 맞는 설정 코드로 정리해 드릴 수 있습니다.
