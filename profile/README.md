# I Book U

> 도서를 위한 모든 것, I Book U

**I Book U**(아이북유)는 도서 리뷰를 나누고, 찾는 책을 빌릴 수 있는 주변 도서관을 알려 주는 Android 앱입니다.  
리뷰에 독서 장소를 함께 남길 수 있어, 내 주변 사람들이 어떤 책을 읽는지 지도에서 볼 수 있습니다.

---

## 주요 기능

**도서 찾기**
- 도서명, 글쓴이, 출판사로 도서 검색, 연관 검색어와 최근 검색어 제공
- 도서 소개와 평균 별점, 리뷰를 모은 도서 상세 화면
- 최근 30일 대출 데이터를 바탕으로 한 인기 도서

**리뷰**
- 별점, 후기, 스포일러 여부를 담은 리뷰 작성
- 지도에서 고른 독서 장소를 리뷰에 첨부 (건너뛰기 가능)
- 최신순, 오래된순, 별점순 정렬과 스포일러 제외 필터
- 현재 위치 주변에 남겨진 리뷰를 지도로 조회

**주변 도서관**
- 현재 위치 주변의 도서관을 지도에 표시하고, 선택한 도서의 대출 가능 여부를 마커로 구분
- 도서관까지의 거리 안내, 전화 걸기와 홈페이지 연결
- 도서관까지의 도보 경로 표시

**회원**
- 이메일 인증 코드를 이용한 회원가입, 로그인과 자동 로그인

---

## 전체 구성

```mermaid
flowchart LR
    App["I Book U Android 앱<br/>(library-android)"]
    Backend["API 서버<br/>(library-backend)"]
    DB[("MariaDB")]
    Mail["메일 서버<br/>(SMTP)"]
    NL["국립중앙도서관<br/>Open API"]
    Naru["도서관 정보나루<br/>Open API"]
    Naver["네이버 지도"]
    TMap["TMAP API"]

    App -->|"회원, 도서, 리뷰, 도서관,<br/>연관 검색어, 인기 도서, 도보 경로"| Backend
    App -->|"지도 표시"| Naver
    Backend -->|"회원, 리뷰, 도서관 위치"| DB
    Backend -->|"도서 검색, 서지 정보, 연관 검색어"| NL
    Backend -->|"표지, 도서 소개, 대출 가능 여부, 인기 도서"| Naru
    Backend -->|"도보 경로"| TMap
    Backend -->|"인증 코드 발송"| Mail
```

- 도서 정보는 국립중앙도서관과 도서관 정보나루에서 실시간으로 조회하고, 여기에 직접 쌓은 리뷰의 평균 별점을 더해 앱에 전달합니다.
- 주변 도서관은 DB에 저장된 도서관 위치로 찾고, 도서관별 대출 가능 여부는 도서관 정보나루에서 확인합니다.
- 연관 검색어, 인기 도서, 도보 경로도 백엔드가 외부 API를 대신 호출해 앱에 전달합니다. 앱이 직접 사용하는 외부 서비스 키는 네이버 지도뿐입니다.

---

## 저장소

| 저장소 | 공개 범위 | 역할 |
|--------|-----------|------|
| [`library-backend`](https://github.com/project-ibooku/library-backend) | 공개 | 회원, 도서, 리뷰, 도서관 REST API 서버, 외부 API 연동 |
| [`library-android`](https://github.com/project-ibooku/library-android) | 공개 | I Book U Android 앱 |

---

## 기술 스택

**Android**
- Kotlin, Jetpack Compose
- Hilt, Coroutines / Flow, Retrofit
- 네이버 지도 SDK

**Backend**
- Java, Spring Boot
- Spring Data JPA, Spring Security
- MariaDB
- springdoc-openapi (Swagger UI)

**CI/CD**
- GitHub Actions, Docker

---

## 팀원

| 이름 | GitHub | 역할 |
|------|--------|------|
| Jaeyong Han | [@rigizer](https://github.com/rigizer) | 백엔드 개발, 배포 자동화 |
| Yuho Lee | [@YuhoLee](https://github.com/YuhoLee) | Android 앱 개발 |
