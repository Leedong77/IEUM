# 이음(IEUM)

여러 업체가 구독해서 쓰는 그룹웨어와, 그 그룹웨어를 무료 체험·구독으로 파는 서비스 운영 플랫폼을 합친 Spring MVC 웹 서비스입니다.
쌍용교육센터 Java 과정의 6인 팀 프로젝트입니다.

- 기간: 2026.10.26 ~ 2026.11.13 (약 3주, 11/13 발표)
- 인원: 6명 (모듈별로 담당을 나눔, 프론트 담당 2명 포함)
- 팀 원본 저장소: [fds213/IEUM](https://github.com/fds213/IEUM). 팀 작업은 원본에서 PR로 진행했고, 이 저장소는 그 기록을 옮겨 온 사본입니다.

| 공지 게시판 (본인 담당) | 일정 (본인 담당) |
|---|---|
| ![공지 게시판](docs/images/notice.png) | ![일정](docs/images/schedule.png) |

> 팀 시연 영상(`docs/9. 발표자료 및 시연영상`)에서 뽑은 화면입니다. 업체·직원은 시연용 가짜 자료입니다.

## 주요 기능

| 구분 | 기능 |
|---|---|
| 그룹웨어 | 전자결재(휴가·장비 신청, 결재자 2명 순차 승인), 근태(지문 단말기 시뮬레이터, 연차·반차), 일정, 공지·부서·익명 게시판, 채팅(WebSocket), IT 티켓(장애 접수·장비 지급), 자산, 지점·공통 지도, 알림 |
| 운영 플랫폼 | 상품 홈페이지, 무료 체험 신청(업체 코드·관리자 계정 발급, 이메일 인증), 토스페이먼츠 테스트 결제와 구독, 운영자 메뉴 |
| 공통 | 업체 코드 + 사번 로그인(Spring Security), 역할별 권한(업체 관리자·인사·IT·일반 직원·운영자), PWA 설치 |

여러 업체가 같은 DB를 사용합니다. 제가 맡은 공지와 일정에서는 로그인한 사용자의 업체 번호를 기준으로 다른 업체의 자료에 접근하지 못하도록 제한합니다.

## 기술

| 구분 | 기술 |
|---|---|
| 서버 | Java 11, Spring Framework 5.3 (XML 설정), Spring Security 5.8, MyBatis |
| 화면 | JSP·JSTL, jQuery·Ajax (화면이 JSON API를 호출) |
| DB | Oracle XE 21c |
| 빌드·실행 | Maven(WAR), Apache Tomcat 9 |
| 테스트·CI | JUnit 5, Spring Test, GitHub Actions |
| 외부 연동 | 카카오 지도, 토스페이먼츠(테스트 결제), 메일 발송(SMTP) |
| 협업 | Git·GitHub (develop 브랜치에 PR, 리뷰 1명 승인 후 병합), Claude Code |

수업에서 배운 구성(Spring MVC + MyBatis + Oracle + Tomcat)을 그대로 쓰기로 팀에서 정했고, Spring Boot와 JPA는 쓰지 않았습니다.

## 구조

![아키텍처](docs/8.%20아키텍처/이음_아키텍처.png)

- 패키지는 `controller → service → dao → mapper` 계층으로 나누고, 모듈 15개(`approval`, `schedule`, `board`, `location` 등)는 담당과 URL·JSP 폴더를 나누는 단위로 씁니다.
- DB 설계: [ERD](docs/4.%20ERD/이음_ERD.png), [테이블정의서](docs/5.%20DB/이음_테이블정의서.pdf), 스크립트는 [`db/`](db/)
- 기획 문서: [요구분석서](docs/이음_요구분석서.md), [기능명세서](docs/이음_기능명세서.md), [화면목록서](docs/6.%20화면목록서/), [UI설계서](docs/7.%20UI설계서/)
- 시연 영상 5편: [`docs/9. 발표자료 및 시연영상`](docs/9.%20발표자료%20및%20시연영상/)

## 내가 맡은 부분 (이동희)

팀에서는 `ckdnffld13-crypto` 계정을 사용했습니다. [팀 저장소에서 병합된 제 PR 31건 보기](https://github.com/fds213/IEUM/pulls?q=is%3Apr+author%3Ackdnffld13-crypto+is%3Amerged) (문서 포함)

- [#43 개인 일정 삭제 권한](https://github.com/fds213/IEUM/pull/43) · 팀 리뷰를 반영해 작성자만 개인 일정을 삭제할 수 있도록 변경
- [#46 업체별 데이터 분리 테스트](https://github.com/fds213/IEUM/pull/46) · 다른 업체의 공지와 일정에 접근할 수 없는지 확인
- [#198 공지 댓글 등록과 삭제](https://github.com/fds213/IEUM/pull/198) · 댓글 등록과 공지 삭제가 겹칠 때 공지 행을 잠가 처리 순서를 보장

공지 게시판·일정·공통 지도의 Controller부터 SQL과 화면까지 맡았고, 홈 화면과 기안 작성·장애 접수·결재함 화면 정리도 했습니다.

| 기능 | 한 일 | 주요 파일 |
|---|---|---|
| 공지 게시판 | 공지와 첨부파일 관리, 댓글 등록·삭제 API. 공지 작성·수정·삭제는 업체 관리자와 인사 담당자만 할 수 있습니다. 공지를 볼 수 있는 직원은 댓글을 달 수 있고, 댓글 작성자와 업체 관리자·인사 담당자는 댓글을 삭제할 수 있습니다. | `BoardController`, `NoticeService`, `NoticeMapper.xml` |
| 일정 | 개인·부서·전사 일정 조회·등록·수정·삭제, 부서 일정 권한, 휴가가 최종 승인되면 결재 모듈이 부르는 휴가 일정 만들기(`addLeaveEvents`) | `ScheduleController`, `ScheduleService`, `ScheduleMapper.xml` |
| 공통 지도 | 카카오 지도 주소·장소 검색, 마커 등록(직원 누구나)·수정·삭제(관리자·인사) | `WorkMapController`, `WorkMapService`, `WorkMapMapper.xml` |
| 테스트 | 가짜 DAO를 사용해 다른 업체의 공지·일정에 대한 조회·수정·삭제 요청이 404로 거절되고 데이터가 바뀌지 않는지 확인 | `NoticeCompanyIsolationTest`, `ScheduleCompanyIsolationTest` |

담당 기능은 Claude Code가 작성한 코드를 바탕으로 구현하고, PR을 통해 팀원들과 변경 사항을 검토했습니다. 개인 일정 삭제 권한은 리뷰를 반영해 수정했고, 공지 댓글의 동시성 문제는 팀원이 먼저 작업한 부서 게시판의 처리 방식을 참고했습니다. 당시 구현 비율과 검토 범위는 [팀의 AI 활용 기록](docs/11.%20팀원%20별%20AI%20사용%20비율/)에 남겼습니다.

## 고민하고 해결한 것

### 1. 댓글 저장과 공지 삭제가 동시에 일어나면
댓글을 저장하는 사이에 관리자가 그 공지를 지우면, 지워진 공지에 댓글만 남을 수 있었습니다. 저장 전에 공지가 있는지 확인하는 것만으로는 확인과 저장 사이에 삭제가 끼어드는 것을 막지 못합니다.

댓글 저장(`@Transactional`) 안에서 먼저 `SELECT ... FOR UPDATE`로 공지 행을 잠그게 했습니다. 팀장이 부서 게시판에 먼저 넣은 방식을 공지에 맞춰 옮겼습니다. 이제 두 요청은 차례대로 처리되고, 삭제가 먼저면 댓글 저장은 404, 댓글이 먼저면 삭제가 그 댓글까지 함께 삭제 표시합니다.

```xml
<select id="lockNotice" resultType="long">
    SELECT p.post_id FROM post p ...
     WHERE p.company_id = #{companyId} AND p.post_id = #{postId} AND p.deleted_at IS NULL
       FOR UPDATE OF p.post_id
</select>
```

### 2. 달력에서 응답이 오기 전에 날짜를 누르면
달을 넘기면 화면이 먼저 다음 달로 바뀌고 Ajax 응답은 나중에 왔습니다. 그 사이에 날짜를 누르거나 일정을 추가하면, 화면에 보이는 달과 실제로 읽어 온 일정이 어긋났습니다(리뷰에서 지적받음).

응답을 받은 뒤에 보이는 달과 고른 날짜를 바꾸도록 순서를 바꾸고, 요청마다 번호를 붙여 늦게 도착한 예전 응답은 버리게 했습니다.

### 3. 다른 업체 데이터에 번호로 접근하면
공지와 일정은 로그인한 사용자의 업체 번호를 기준으로 조회합니다. 다른 업체의 자료에 접근하면 해당 번호의 자료가 존재하는지 알 수 없도록 404를 반환합니다.

JUnit 테스트에서는 가짜 DAO로 서비스가 로그인한 사용자의 업체 번호를 전달하고 다른 업체의 요청을 거절하는지 확인합니다. 실제 Oracle에서 실행되는 쿼리의 조건은 [공지 매퍼](src/main/resources/mapper/NoticeMapper.xml)에서 볼 수 있습니다.

## 실행

1. Oracle XE 21c에 계정을 만들고 [`db/README.md`](db/README.md) 순서대로 `db/ddl/IEUM_DDL.sql` → `db/data/IEUM_COMMON_CODE_DML.sql` → `db/data/init_auth_data.sql`을 실행합니다.
2. `src/main/resources/config/`의 `*.properties.example`을 복사해 `.example`을 뗀 파일을 만들고 DB 계정, 카카오 지도 키 등을 넣습니다. 이 파일들은 GitHub에 올라가지 않습니다.
3. `mvn package`로 만든 `target/*.war`를 Tomcat 9에 올리거나, STS에서 Tomcat 9 서버로 실행합니다.

테스트: `mvn test`
