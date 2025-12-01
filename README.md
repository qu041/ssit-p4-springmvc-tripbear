# TripBear 🐻

TripBear는 사용자가 여행 일정을 생성, 관리 및 최적화할 수 있도록 돕는 종합 여행 계획 애플리케이션입니다. AI 기술을 활용하여 개인화된 경로 추천을 제공하며, 실시간 날씨 데이터를 통합하여 원활한 여행 경험을 보장합니다.

## 🌟 주요 기능

*   **AI 기반 경로 계획**:
    *   **Google Gemini AI**를 활용하여 사용자 선호도에 따른 최적의 여행 경로를 제안합니다.
    *   **네이버 지도** 및 **카카오 로컬** API를 통합하여 정확한 위치 서비스와 내비게이션을 제공합니다.
    *   AI가 생성한 경로를 저장하고 조회할 수 있습니다.
*   **날씨 통합**:
    *   **OpenWeatherMap API**를 사용하여 실시간 날씨 업데이트를 제공합니다.
    *   현재 날씨 상황에 따른 여행 조언을 제공합니다.
*   **커뮤니티 게시판**:
    *   다른 사용자들과 여행 경험 및 팁을 공유할 수 있습니다.
    *   게시물에 대한 완전한 CRUD 기능을 제공합니다.
*   **예약 시스템**:
    *   플랫폼을 통해 숙소와 액티비티를 직접 예약할 수 있습니다.
*   **사용자 관리**:
    *   **Spring Security**를 사용한 안전한 인증 및 권한 부여를 제공합니다.
    *   프로필 및 저장된 경로를 관리할 수 있는 마이 페이지를 제공합니다.
*   **관리자 대시보드**:
    *   사용자, 게시물 및 시스템 설정을 관리할 수 있습니다.

## 🛠 기술 스택

### Backend
*   **Java 11**
*   **Spring Framework 5.0.7.RELEASE** (Spring Legacy Project)
*   **Spring Security**
*   **MyBatis 3.5.11**
*   **Oracle Database 23c** (ojdbc8)
*   **Maven**

### Frontend
*   **JSP (JavaServer Pages)**
*   **Apache Tiles 3**
*   **HTML5 / CSS3 / JavaScript**

### APIs & Libraries
*   **Google Gemini API**
*   **OpenWeatherMap API**
*   **Naver Maps API**
*   **Kakao Maps API**
*   **Lombok**
*   **Gson**
*   **JavaMail** (이메일 인증용)
*   **Swagger** (API 문서화용)

## ⚙️ 설정 및 설치

### 필수 조건
*   JDK 11
*   Apache Tomcat 9.0 이상
*   Oracle Database

### 설정
1.  **저장소 복제 (Clone)**
    ```bash
    git clone [repository_url]
    ```
2.  **데이터베이스 설정**
    *   `src/main/webapp/WEB-INF/spring/root-context.xml` 파일에서 데이터베이스 연결 설정을 업데이트합니다.
    *   Oracle 데이터베이스가 실행 중이고 스키마가 생성되어 있는지 확인합니다.
3.  **API 키**
    *   각 서비스 파일 또는 설정 속성에 Gemini, OpenWeatherMap, Naver, Kakao의 API 키를 추가합니다.
4.  **빌드 및 실행**
    *   Maven을 사용하여 프로젝트를 빌드합니다:
        ```bash
        mvn clean install
        ```
    *   생성된 WAR 파일을 Tomcat 서버에 배포합니다.
    *   `http://localhost:8080/trip` (컨텍스트 경로는 다를 수 있음)에서 애플리케이션에 접속합니다.

## 📂 프로젝트 구조

```
TripBear
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com
│   │   │       └── project
│   │   │           └── trip
│   │   │               ├── AI              # AI 경로 추천 및 헬스케어 서비스
│   │   │               ├── admin           # 관리자 기능 (회원, 게시글 관리)
│   │   │               ├── auth            # Spring Security 인증/인가
│   │   │               ├── board           # 커뮤니티 게시판 (CRUD)
│   │   │               ├── common          # 공통 유틸리티 및 설정
│   │   │               ├── mypage          # 마이페이지 (내 정보, 찜 목록)
│   │   │               ├── reservation     # 예약 시스템
│   │   │               └── weather         # 날씨 정보 및 조언 서비스
│   │   ├── resources
│   │   │   ├── config                  # 설정 파일
│   │   │   ├── mappers                 # MyBatis 매퍼 XML
│   │   │   ├── log4j.xml               # 로깅 설정
│   │   │   └── log4jdbc.log4j2.properties # JDBC 로깅 설정
│   │   └── webapp
│   │       ├── WEB-INF
│   │       │   ├── spring              # Spring 설정 (root, security, servlet)
│   │       │   ├── views               # JSP 뷰 파일
│   │       │   ├── tiles.xml           # Tiles 레이아웃 설정
│   │       │   └── web.xml             # 배포 서술자
│   │       └── resources               # 정적 리소스 (CSS, JS, Img)
│   └── test                            # 단위 테스트
└── pom.xml                             # Maven 의존성 관리
```
