## Apache → Nginx 전환 배경

초기에는 Apache(httpd)를 사용하고 있었으나,
React SPA + Node.js API 구조로 서비스가 고도화되면서
웹 서버 역할과 현재 구조가 맞지 않아 Nginx로 전환함.

### 기존 Apache 사용 시 문제점

1️⃣ **SPA 서브패스 배포에 부적합**

- React SPA를 `/crawler` 같은 서브 경로에 배포할 경우:
    - URL rewrite
    - fallback 설정
    - 정적 파일 처리
      를 세밀하게 제어해야 함

- Apache에서도 가능은 하나:
    - `.htaccess` 또는 `mod_rewrite` 의존
    - 설정이 분산되고 디버깅이 어려움

---

2️⃣ **Node.js Reverse Proxy 운용에 불편**

- Node API를 Apache 뒤에서 프록시로 운용 시:
    - 설정 가독성이 떨어짐
    - WebSocket / HTTP/1.1 헤더 처리 번거로움

- 단순 프록시 역할에 Apache는 과한 구성

---

3️⃣ **운영 관점에서 역할 분리가 애매함**

- Apache:
    - PHP 중심 구조에 최적화
    - 애플리케이션 서버 성격이 강함

- 현재 서비스는:
    - React (정적 파일)
    - Node.js (API 서버)
    - Python (크롤러, 배치)

- 웹 서버는 **“앞단 트래픽 처리 + 라우팅” 역할만 수행**하는 게 적절

---

### Nginx 선택 이유

1️⃣ **정적 파일 서빙에 특화**

- React build 결과물 서빙에 최적
- 이벤트 기반 구조로 리소스 사용량이 적음

---

2️⃣ **Reverse Proxy 설정이 직관적**

```nginx
location /crawler/api/ {
    proxy_pass http://127.0.0.1:10001/api/;
}
```

- Node.js API와의 역할 분리가 명확
- HTTP → HTTPS, 경로별 라우팅 처리 용이

---

3️⃣ **SPA fallback 및 서브패스 제어에 강점**

```nginx
try_files $uri $uri/ index.html;
```

- React Router 기반 SPA 구조와 잘 맞음
- `/crawler`, `/crawler/임의경로` 처리 로직을 명확히 제어 가능

---

4️⃣ **운영/확장 관점에서 표준적인 선택**

- Nginx + Node.js 조합은 실무에서 가장 보편적인 구조
- 향후:
    - 로드밸런싱
    - 캐싱
    - 보안 헤더
    - 트래픽 제어
      확장이 용이함

---

### 전환 결과

- Apache(httpd) 완전 제거
- Nginx 단독으로 80/443 포트 처리
- React SPA(`/crawler`) 정상 배포
- Node API Reverse Proxy 안정화
- HTTP → HTTPS 리다이렉트 일원화

**웹 서버는 Nginx, 애플리케이션은 Node.js**라는
명확한 역할 분리 구조로 정리됨
