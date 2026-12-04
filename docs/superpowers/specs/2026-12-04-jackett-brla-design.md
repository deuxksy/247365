# Jackett on BRL-A Design

- [배경 및 의도](#배경-및-의도)
- [목표 / 비목표 / 안티목표](#목표--비목표--안티목표)
- [제약 조건](#제약-조건)
- [접근 방식 비교 (Approaches)](#접근-방식-비교-approaches)
- [확정 설계 (Decided How)](#확정-설계-decided-how)
- [구현자 위임 사항](#구현자-위임-사항)

## 배경 및 의도

로컬 macOS에서 실행 중인 Jackett을 상시 가동 OCI ARM64 호스트(`brla`)로 이전해 메인 Torznab 검색 서버로 운영한다. `brla`에는 이미 `gluetun`(Surfshark Singapore VPN + HTTP proxy `:8888`)과 `flaresolverr`(:8191)가 Docker `proxy` 네트워크로 실행 중이므로, Jackett을 같은 호스트에 두면 KR 차단 우회와 Cloudflare 해제를 내부망 저지연으로 직접 연동할 수 있다. 로컬 Jackett은 개발 테스트 및 `brla` 장애 시 fallback 용도로 유지한다(클라이언트 fallback 로직은 `Meridian-X` 별도 spec에서 다룬다).

## 목표 / 비목표 / 안티목표

- **목표 (Goals)**
  - `brla`에 독립 Ansible role(`jackett`)로 Jackett 컨테이너를 선언적 배포한다.
  - Tailnet 인터페이스(`:9117`)에만 바인딩해 외부 인터넷 노출 없이 Meridian-X 및 로컬 브라우저에서 접근한다.
  - Docker `proxy` 네트워크로 `gluetun:8888`(HTTP proxy)과 `http://flaresolverr:8191`에 자동 연결한다.
  - `JACKETT_API_KEY`는 `secrets/.env.sops`로 관리하고, 공개 인덱서 6개와 `ServerConfig.json` 초기 구성을 선언적으로 시드해 재구축 시 수동 재설정을 없앤다.
  - `homepage`와 `gatus` 모니터링에 연동한다.
- **비목표 (Non-goals)**
  - `Meridian-X` 클라이언트 설정 변경 및 자동 fallback 구현 (`Meridian-X` 별도 spec/plan).
  - 로컬 Jackett 컨테이너 제거 또는 양방향 설정 실시간 동기화.
  - `tailscale serve` HTTPS 리버스 프록시 구성 (필요 시 후속 추가).
- **안티목표 (Anti-goals)**
  - `APIKey` 또는 향후 추가될 수 있는 인증 정보를 평문으로 git에 커밋하는 것.
  - Ansible 재실행 시 Web UI에서 수동으로 추가/수정한 인덱서나 `InstanceId`를 덮어써 유실하는 것.
  - Jackett 포트를 `0.0.0.0:9117`로 열어 공용 네트워크에 노출하는 것.

## 제약 조건

- 호스트 아키텍처: OCI ARM A1 (`arm64`), `lscr.io/linuxserver/jackett:latest` multi-arch 이미지 사용.
- 기존 `gluetun` role이 생성·사용하는 외부 Docker 네트워크 `proxy`가 선행 존재해야 한다(`playbook-brla.yml`에서 `gluetun` 이후 배치).
- `Jackett` 설정 스키마 확인값(로컬 컨테이너 실측 기준):
  - `ServerConfig.json`: `ProxyType: 0` (HTTP), `ProxyUrl: "gluetun"`, `ProxyPort: 8888`, `FlareSolverrUrl: "http://flaresolverr:8191"`, `FlareSolverrMaxTimeout: 55000`.
  - 헬스체크 엔드포인트: `GET /health` → HTTP `200` (`{"status":"OK"}`).
- 로컬 활성 인덱서 6개(`pornotorrent`, `pussytorrents`, `sukebeinyaasi`, `thepiratebay`, `u3c3`, `xxxclub`)는 전부 공개 인덱서로 민감정보 없음.

## 접근 방식 비교 (Approaches)

### 1. Role 위치 및 네트워크

| 방식 | 요약 | 트레이드오프 |
| :--- | :--- | :--- |
| **A. 별도 `jackett` role + 외부 `proxy` 네트워크 (선택)** | `/data/jackett/docker-compose.yml` 독립 관리, `proxy` 네트워크로 `gluetun`/`flaresolverr` 참조, tailnet IP `:9117` 바인딩 | role 1개 증가, 대신 `--tags jackett` 단독 배포 가능 및 `gluetun` 재시작과 라이프사이클 독립 |
| B. `gluetun` role 통합 + `proxy` 네트워크 | `/data/gluetun/docker-compose.yml`에 `flaresolverr`와 함께 배치 | 파일 수 최소(KISS), 그러나 Jackett 변경 시 `gluetun` role 전체 실행 필요 |
| C. `gluetun` role 통합 + `network_mode: service:gluetun` | 전 트래픽 강제 VPN(kill-switch) | 누수 원천 차단, 그러나 `:9117` 포트를 `gluetun`에 결합해야 하고 `gluetun` 재생성 시 Jackett 네트워크 단절 |

**선택 이유**: 관심사 분리와 독립 배포(`--tags jackett`), `gluetun` 재시작 내성을 확보하면서도 `proxy` 내부망 연동 이점을 그대로 취한다.

### 2. 설정 및 인덱서 프로비저닝

| 방식 | 요약 | 트레이드오프 |
| :--- | :--- | :--- |
| **A. 선언적 초기 시드 (`force: false`) (선택)** | `JACKETT_API_KEY`는 `.env.sops` 주입, `ServerConfig.json` 템플릿 + 공개 인덱서 6개를 `force: false`로 배포 | 재구축 시 수동 작업 0, 로컬과 `APIKey` 통일 가능. Web UI 변경분은 repo에 자동 역동기화되지 않음 |
| B. 컨테이너만 배포 + 로컬 1회 `rsync` | 볼륨 마운트만 구성하고 설정은 수동 운영 | 가장 단순하나 재구축 시 수동 복구 필요 |
| C. 전체 설정 `sops` 암호화 번들 | `ServerConfig.json` + `Indexers/` 전체를 암호화 보관 | 향후 private tracker 대응 유리하나 현재 전부 공개 인덱서라 과잉(YAGNI) |

**선택 이유**: `247365`의 선언적 재구축 원칙을 지키면서도, `force: false`로 운영 중 Web UI 변경 보존과 단순성을 함께 만족한다.

## 확정 설계 (Decided How)

- **Ansible role**: `ansible/roles/jackett/` 신설, `ansible/playbook-brla.yml`의 `gluetun` role 이후에 `tags: jackett`로 등록.
- **디렉토리 및 볼륨**: `/data/jackett/docker-compose.yml`, `/data/jackett/config:/config` (`owner/group: ubuntu`).
- **Docker Compose**:
  - 이미지: `lscr.io/linuxserver/jackett:latest`, `container_name: jackett`, `restart: unless-stopped`.
  - 환경변수: `PUID`, `PGID`, `TZ=Asia/Seoul`, `AUTO_UPDATE=true`.
  - 포트: `{{ jackett_ts_ip.stdout }}:9117:9117` (tailnet IPv4 전용).
  - 네트워크: `proxy` (`external: true`).
- **시크릿**: `secrets/.env.sops`에 `JACKETT_API_KEY` 추가(로컬 Jackett과 동일 키 사용 가능). role 실행 시 `ansible.builtin.assert`로 환경변수 존재 확인(`no_log: true`).
- **선언적 시드**:
  - `/data/jackett/config/Jackett/ServerConfig.json`: Jinja2 템플릿으로 `APIKey`, `AllowExternal: true`, `ProxyType: 0`, `ProxyUrl: "gluetun"`, `ProxyPort: 8888`, `FlareSolverrUrl: "http://flaresolverr:8191"`, `FlareSolverrMaxTimeout: 55000` 설정 (`force: false`, `mode: "0600"`).
  - `/data/jackett/config/Jackett/Indexers/*.json`: 6개 공개 인덱서 JSON을 `roles/jackett/files/indexers/`에서 복사 (`force: false`).
- **모니터링 연동**:
  - `gatus`: `ansible/roles/gatus/files/config.yaml`의 `BRL-A Infrastructure` 그룹에 `http://jackett:9117/health` (`[STATUS] == 200`) 추가.
  - `homepage`: `ansible/roles/homepage/files/config/services.yaml`에 Jackett 카드(`container: jackett`, `server: my-docker`, tailnet href) 추가.

## 구현자 위임 사항

- `PUID`/`PGID`는 `ubuntu` 유저 UID/GID(1000) 고정 또는 태스크 조회 중 기존 `247365` role 관례에 맞춰 결정.
- `homepage/files/config/services.yaml` 내 구체적 그룹 배치(`Network` 하단 등)와 아이콘 지정.
- `ansible-playbook --syntax-check` 및 배포 후 `brla`에서 `curl http://<ts-ip>:9117/health` 및 Torznab 검색 스모크 테스트 절차.
