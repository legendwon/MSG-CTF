# OAuth CTF Advanced

OAuth 2.0 인증 서버, 클라이언트, 리소스 서버로 이뤄진 웹 해킹 CTF 문제입니다.
여러 취약점을 순서대로 이어서 관리자 권한을 얻고 플래그를 가져오는 것이 목표입니다.

- 플래그 형식: `MSG{...}`
- 진입점: `http://localhost:8080` (nginx 하나만 외부에 열려 있습니다)

## 빠른 시작

Docker와 Docker Compose가 필요합니다.

```bash
# 1. 환경 변수 파일 만들기
cp .env.example .env

# 2. JWT 시크릿 생성 (.env의 JWT_SECRET 값을 직접 바꿔도 됩니다)
python3 -c "import secrets; print(secrets.token_urlsafe(64))"

# 3. 실행
docker-compose up -d
```

`.env`에서 바꿀 값은 두 가지입니다.

| 변수 | 설명 |
| --- | --- |
| `JWT_SECRET` | 토큰 서명 키. 반드시 새로 생성한 값을 쓰세요. |
| `BASE_URL` | 접속 주소. 로컬은 `http://localhost:8080`, 외부 공개 시 해당 도메인 |

종료는 `docker-compose down`, 데이터까지 지우려면 `docker-compose down -v`입니다.

## 구성

```
.
├── auth-server/       OAuth 2.0 인증 서버 (Flask + SQLite)
├── client/            데모 OAuth 클라이언트 (Flask)
├── resource-server/   보호된 API 서버 (Flask)
├── nginx/             리버스 프록시 설정
├── docker-compose.yml
└── .env.example
```

| 서비스 | 역할 | 외부 노출 |
| --- | --- | --- |
| nginx | 단일 진입점 | 8080 |
| auth-server | 인증·토큰 발급 | nginx 경유 |
| client (fresh-client) | 데모 클라이언트 | nginx 경유 |
| resource-server | 보호된 API | nginx 경유 |

네트워크는 `auth-network`(내부 전용), `frontend-network`, `api-network`로 나뉘어 있어서 인증 서버와 리소스 서버는 서로 직접 통신하지 못합니다.

## 운영 (선택)

대회용으로 GCP에 배포할 때 쓰는 스크립트와 가이드입니다. 문제를 풀 때는 필요하지 않습니다.

| 파일 | 용도 |
| --- | --- |
| [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) | GCP 배포 가이드 (사양 산정, 방화벽, 배포 순서) |
| `prepare-deploy.sh` | 배포용 파일만 모은 디렉터리 만들기 (로컬 실행) |
| `deploy.sh` | 인스턴스에서 서비스 실행 |
| `monitor.sh` | 실행 중인 서비스 상태 확인 |
| `quick-scale.sh` | 이미지 기반으로 인스턴스 빠르게 추가 |

## 참고 자료

- [RFC 6749 - OAuth 2.0 Framework](https://datatracker.ietf.org/doc/html/rfc6749)
- [RFC 7636 - PKCE](https://datatracker.ietf.org/doc/html/rfc7636)
- [RFC 7591 - Dynamic Client Registration](https://datatracker.ietf.org/doc/html/rfc7591)

## 주의

이 프로젝트에는 일부러 취약하게 만든 코드가 들어 있습니다.
실제 서비스에 쓰지 말고, 격리된 환경에서만 실행하세요.
