# 박영규

안정적이고 유지보수하기 쉬운 서비스 개발에 관심이 있는 백엔드 개발자입니다.

## Projects

### [알뿌: 알고리즘 채점 플랫폼](https://algorithm.zzanggyu.com)

알고리즘 문제를 풀고, 제출한 코드의 실행 결과를 확인할 수 있는 온라인 채점 서비스입니다.

**개인 프로젝트**

백엔드와 채점 워커를 개발하고 인프라 구축과 운영을 담당했습니다.

- **백엔드 및 채점 워커 개발:** Spring Boot API 서버와 Go 채점 워커를 분리하고, 문제 조회와 코드 제출, 채점 기능을 구현했습니다.
- **실행 환경 격리:** 제출 코드를 Docker 컨테이너에서 실행하고, 네트워크 접근을 차단했습니다. 실행 시간과 메모리 사용량에도 제한을 적용했습니다.
- **검색 성능 개선:** 30만 건 데이터에서 인덱스를 최적화해 검색 p95 지연 시간을 32.75ms에서 1.82ms로 약 94% 단축했습니다.
- **배포 및 운영:** AWS EC2와 Docker 기반 실행 환경을 구성하고 서비스를 배포해 운영했습니다.

[서비스](https://algorithm.zzanggyu.com) | [GitHub](https://github.com/toctoce/ps-platform)

### [공공주택 복덕방: 공공주택 정보 서비스](https://bokduckbang.com)

지도에서 공공임대주택의 위치와 임대 조건, 모집 공고를 함께 확인할 수 있는 서비스입니다.

**5인 팀 프로젝트**

인프라 구축과 운영을 담당했습니다.

- **배포 자동화:** SSH 접근이 제한된 환경에서 GitHub Actions와 self-hosted runner 기반 CI/CD를 구축했습니다.
- **모니터링 구축:** Prometheus, Grafana, Alloy, Loki로 지표와 로그를 통합해 운영 상태 확인과 장애 원인 분석을 지원했습니다.
- **장애 대응:** 응답 지연과 HTTP 5xx 오류에 대한 Discord 알림을 구성했습니다. traceId로 요청과 로그를 연결해 병목을 분석하고 해결했습니다.

[서비스](https://bokduckbang.com) | [GitHub](https://github.com/woowacourse-teams/2026-toadzip)

## Tech Stack

**Languages & Backend**
![Java](https://img.shields.io/badge/Java-007396?style=flat\&logo=openjdk\&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat\&logo=go\&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat\&logo=python\&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat\&logo=springboot\&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-59666C?style=flat\&logo=hibernate\&logoColor=white)

**Data**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat\&logo=postgresql\&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat\&logo=mysql\&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat\&logo=redis\&logoColor=white)

**Infra & Cloud**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat\&logo=docker\&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat\&logo=githubactions\&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat\&logo=linux\&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat\&logo=amazonwebservices\&logoColor=white)
![Naver Cloud](https://img.shields.io/badge/Naver%20Cloud-03C75A?style=flat\&logo=naver\&logoColor=white)

## Stats

[![Youngkyu's GitHub stats](https://github-stats-extended.vercel.app/api?username=toctoce)](https://github.com/toctoce/github-readme-stats)

## Contact

[GitHub](https://github.com/toctoce) | [블로그](https://velog.io/@toctoce/posts) | [이메일](mailto:ypungkyu0317@gmail.com)

---

## English

### Youngkyu Park

Backend developer interested in building reliable and maintainable services.

### [Alppu: Algorithm Practice and Online Judge Platform](https://algorithm.zzanggyu.com)

An online judge where users can solve algorithm problems, submit code, and view execution results.

**Personal project**

Developed the backend and judge worker and managed infrastructure setup and operations.

- **Backend and judge worker:** Implemented problem browsing, code submission, and judging with a Spring Boot API server and a separate Go judge worker.
- **Execution isolation:** Ran submitted code in Docker containers with network access disabled and time and memory limits enforced.
- **Search performance:** Optimized indexes on a dataset of 300,000 records, reducing p95 search latency from 32.75 ms to 1.82 ms (about 94%).
- **Deployment and operations:** Set up the runtime environment and deployed and operated the service using AWS EC2 and Docker.

[Live Service](https://algorithm.zzanggyu.com) | [GitHub](https://github.com/toctoce/ps-platform)

### [Bokduckbang: Public Housing Information Service](https://bokduckbang.com)

A map-based service that brings together public rental housing locations, rental terms, and application announcements.

**Team project with five members**

Responsible for infrastructure setup and operations.

- **Deployment automation:** Built CI/CD pipelines with GitHub Actions and self-hosted runners in an environment with restricted SSH access.
- **Monitoring:** Integrated metrics and logs using Prometheus, Grafana, Alloy, and Loki to monitor service health and investigate incidents.
- **Incident response:** Configured Discord alerts for response latency and HTTP 5xx errors, and linked requests with logs using traceId to investigate and resolve bottlenecks.

[Live Service](https://bokduckbang.com) | [GitHub](https://github.com/woowacourse-teams/2026-toadzip)
