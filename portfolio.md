# Scraping Dashboard

> **Python 기반 웹 스크래핑 → MariaDB 저장 → Node.js API 제공 → React 시각화**  
> 실제 운영 환경을 고려해 설계한, 키워드 기반 데이터 수집·분석 웹 서비스

🔗 **서비스 URL**: https://www.aahw.site/crawler  
🔒 **HTTPS 적용 완료 (Nginx + SSL)**

---

## 1️⃣ 프로젝트 개요

### 📌 프로젝트 목적

- 특정 웹 사이트들의 데이터를 **자동 수집**
- 키워드를 포함하는 데이터를 **DB에 정규화하여 저장**
- **필터링·집계 API**를 통해 프론트엔드에서 시각화 제공

### 📌 주요 특징

- Python 스크래핑과 Node API 서버 **역할 분리**
- MariaDB 기반 정형 데이터 관리
- Nginx Reverse Proxy + HTTPS 적용
- 운영 중 발생한 이슈를 정리한 **트러블 슈팅 기록 포함**

---

## 2️⃣ 기술 스택 (Tech Stack)

### Frontend

- React
- Zustand
- TanStack Query
- Sass

### Backend

- Node.js
- Express
- REST API

### Scraping

- Python
- Requests / BeautifulSoup

### Database

- MariaDB

### Infra

- Nginx (Reverse Proxy)
- HTTPS (SSL 인증서 적용)

---

## 3️⃣ 시스템 아키텍처 (Architecture)

```
[Web Sites]
     ↓
[Python Scraper]
     ↓
[MariaDB]
     ↓
[Node.js API Server]
     ↓
[React Frontend]
```

### 🔍 설계 의도

- **크롤러와 API 서버 분리**
    - 스크랩핑 실패/지연이 서비스 API에 영향 주지 않도록 설계
- **DB 중심 구조**
    - 모든 데이터는 DB를 기준으로 관리
- **Nginx Reverse Proxy**
    - HTTPS 처리
    - 정적 파일과 API 요청 분리

---

## 4️⃣ 데이터 수집 흐름 (Scraping Flow)

1. Python 스크립트 실행
2. 대상 사이트 HTML 수집
3. 데이터 파싱 및 정규화
4. 키워드를 포함하는 데이터 수집
5. MariaDB 저장
6. Node API에서 데이터 조회 및 가공
7. React에서 시각화

### ✔️ 고려 사항

- 중복 데이터 방지
- 스크랩 실패 시 재시도 가능 구조
- DB 스키마 변경에 유연한 파싱 구조

---

## 5️⃣ API 설계 (Backend API)

### 주요 API 예시

- `GET /api/sites`
- `GET /api/collect/today`
- `GET /api/keywords/aggregate`
- `GET /api/timeline`

### API 설계 포인트

- 필터 조건은 Query Parameter 기반
- 데이터 가공은 API 레벨에서 처리
- 프론트엔드는 **순수 시각화 역할만 담당**

---

## 6️⃣ HTTPS 적용 (Security)

### 적용 내용

- Nginx를 통한 **HTTPS 적용**
- HTTP → HTTPS 리다이렉트 설정
- SSL 인증서 적용

### 적용 이유

- 실제 서비스 환경과 동일한 보안 구성
- API 요청 시 중간자 공격 방지
- 브라우저 보안 경고 제거

---

## 7️⃣ 트러블 슈팅 (Trouble Shooting)

> 실제 운영 중 발생한 문제와 해결 과정을 정리했습니다.

<details>
<summary>🔴 문제 1. Nginx + React SPA 서브패스(/crawler) 배포 트러블슈팅 기록</summary>
<div markdown="1">

## Apache → Nginx 전환 배경

- [페이지 이동하기](./history/Anty/nginx.md)

## 환경

- OS: Amazon Linux (EC2)
- Web Server: Nginx
- Frontend: React (SPA)
- Backend: Node.js (API)
- 배포 경로: `/crawler`
- HTTPS: Let’s Encrypt

---

## 목표 구조

```
https://aahw.site
 └── /crawler        → React SPA
 └── /crawler/api    → Node.js API (localhost)
```

---

## 1. 문제 상황 요약

### 1️⃣ React 화면이 안 뜨거나 흰 화면

- `Unexpected token '<'`
- `manifest.json` 파싱 에러
- 콘솔 에러는 없는데 화면이 비어 있음

### 2️⃣ `/crawler/`는 되는데 `/crawler`는 404

- trailing slash 문제

### 3️⃣ `/crawler/temp` 같은 임의 경로 접근 시 404

- SPA fallback 미동작

### 4️⃣ nginx 설정을 바꿨는데 적용이 안 되는 것처럼 보임

- 실제로는 다른 server/location이 요청을 처리 중

### 5️⃣ nginx가 실행 중인데 `systemctl status nginx`에서 안 보임

- nginx 바이너리/서비스 불일치

---

## 2. 원인 분석

### 🔹 React 서브패스 배포의 핵심

- React를 `/crawler`에 배포할 경우:
    - **빌드 경로(homepage)** 와
    - **라우터 기준(basename)** 이 둘 다 필요

```json
// package.json
{
    "homepage": "/crawler"
}
```

```jsx
<BrowserRouter basename="/crawler">
```

---

### 🔹 Nginx alias + try_files + root 조합 문제

초기 설정에서는:

```nginx
server {
    root /var/www/html;

    location /crawler/ {
        alias /var/www/html/crawler/;
        try_files $uri $uri/ /index.html;
    }
}
```

이 상태에서 `/crawler/temp` 요청 시:

```
/index.html
→ /var/www/html/index.html (존재하지 않음)
→ 404
```

👉 **server root 때문에 fallback이 잘못된 경로를 탐색**

---

## 3. 해결 방법

### ✅ 1️⃣ server root 제거 (가장 깔끔한 해결)

```nginx
server {
    listen 443 ssl;
    server_name aahw.site www.aahw.site;

    ssl_certificate     /etc/letsencrypt/aahw.site.crt;
    ssl_certificate_key /etc/letsencrypt/aahw.site.key;

    location ^~ /crawler/api/ {
        proxy_pass http://127.0.0.1:10001/api/;
    }

    location = /crawler {
        return 301 /crawler/;
    }

    location /crawler/ {
        alias /var/www/html/crawler/;
        index index.html;
        try_files $uri $uri/ index.html;
    }
}
```

---

### ✅ 2️⃣ HTTP → HTTPS 강제 리다이렉트

```nginx
server {
    listen 80;
    server_name aahw.site www.aahw.site;

    return 301 https://$host$request_uri;
}
```

---

## 4. 디버깅에 사용한 방법들

### 🔍 nginx가 실제로 찾는 파일 확인

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

중요 로그:

```
http filename: "/var/www/html/index.html"
open() failed (No such file)
```

→ fallback 경로 문제 확정

---

### 🔍 location 매칭 확인용 헤더 삽입

```nginx
add_header X-Crawler-Location HIT always;
```

→ 요청이 해당 location을 타는지 검증

---

### 🔍 실제 로드된 설정 확인

```bash
sudo nginx -T
```

---

## 5. 최종 상태 체크리스트

```bash
nginx -t
systemctl status nginx
ss -lntp | grep -E ':80|:443'
```

- 80/443 포트 nginx 단독 점유
- `/crawler`, `/crawler/`, `/crawler/temp` 정상 동작
- HTTP → HTTPS 정상 리다이렉트

---

## 6. 정리

- React SPA를 서브패스에 배포할 경우:
    - `homepage` + `basename` 필수

- nginx에서:
    - `alias` 사용 시 `try_files` fallback 경로 주의
    - server `root`와 섞이면 의도치 않은 경로 탐색 발생

- trailing slash 처리 필수
- nginx 설정이 안 먹는 것처럼 보일 땐:
    - **다른 server 블록 / location 우선순위**부터 의심

---

</div>
</details>

---

## 8️⃣ 운영 관점에서의 개선 사항

- 크롤링 실패 이력 관리
- 로그 기반 문제 추적 가능

---

## 9️⃣ 향후 개선 계획 (Future Work)

- Redis 캐싱 도입
- Docker 기반 배포 환경 구성
- 관리자 페이지 고도화

---
