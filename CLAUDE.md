@./.ai/RULES.md

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

OCI Free-Tier(AMD Micro + ARM A1) 인프라 구성 프로젝트. Web Browser만 접근 가능한 환경에서 OpenTofu + Ansible로 프로비저닝하고, Tailscale HTTPS로 서비스에 접근. OpenTofu로 Oracle Cloud 리소스를 관리하고, Ansible로 인스턴스 설정. SOPS(age)로 시크릿을 암호화한다. GitHub Codespaces에서 초기 프로비저닝 후 Tailscale HTTPS로 서비스에 접속한다.

## Prerequisites

- **도구**: `tofu` (OpenTofu), `sops`, `age` (암호화 키), `ansible`
- **키 파일**: 프로젝트 루트에 `keys.txt` (age 개인키, `.gitignore`에 등록됨)
- **환경**: Codespaces(`.devcontainer/`) 또는 로컬
- **R2 자격 증명**: Cloudflare R2의 Access Key ID / Secret Access Key (환경변수 `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` — `tofu init` 시 필요)

## Commands

```bash
# SOPS 시크릿 관리 (keys.txt 필요)
source .env.local          # enc/dec/load alias 로드
dec                        # .env.sops → .env 복호화
enc                        # .env → .env.sops 암호화
load                       # .env 변수를 쉘 환경에 주입

# OpenTofu (opentofu/ 디렉토리에서 실행)
cd opentofu
tofu init                  # Cloudflare R2 backend로 초기화
tofu plan -var-file=terraform.tfvars
tofu apply -auto-approve -var-file=terraform.tfvars

# Ansible (Tailscale 연결 시 실행)
cd opentofu
tofu output -raw ansible_inventory_ini > ../ansible/inventory/hosts.ini
cd ../ansible
ansible-playbook playbook-lt.yml       # AMD Micro(lt): exit node 설정
ansible-playbook playbook-brla.yml     # ARM A1(brla): Docker + 서비스 배포
ansible-playbook playbook-cli-tools.yml # brla: CLI 도구 (yazi + 의존성, SOPS 불필요)

# Ansible 운영 관리 (inventory 생성 후)
ansible-playbook playbook-ops.yml --tags reboot          # lt/brla 병렬 재부팅
ansible-playbook playbook-ops.yml --tags system-update   # apt 업데이트 (lt/brla)
ansible-playbook playbook-ops.yml --tags docker-update   # Docker 이미지 pull + 컨테이너 재시작 (brla)
ansible-playbook playbook-ops.yml --tags health          # health check (uptime, load, disk)

# Ansible 구문 검증 (적용 전, brla Tailscale 접속 불필요)
ansible-playbook --syntax-check ansible/playbook-brla.yml -i ansible/inventory/hosts.ini

# 전체 배포 (setup.sh)
bash setup.sh

# SSH 접속 (IP는 inventory에서 동적 획득)
LT_IP=$(grep 'ansible_host=' ansible/inventory/hosts.ini | head -1 | sed 's/.*ansible_host=\([^ ]*\).*/\1/')
BRLA_IP=$(grep 'ansible_host=' ansible/inventory/hosts.ini | tail -1 | sed 's/.*ansible_host=\([^ ]*\).*/\1/')
ssh ubuntu@$LT_IP                                                     # lt 직접
ssh -o ProxyJump=ubuntu@$LT_IP ubuntu@$BRLA_IP                        # brla (lt 경유)

# 서비스 검증 (brla에서 — 컨테이너는 127.0.0.1 바인딩)
curl -s -o /dev/null -w '%{http_code}' http://localhost:3000           # Homepage
curl -s -o /dev/null -w '%{http_code}' http://localhost:8080           # code-server
curl -s -o /dev/null -w '%{http_code}' http://localhost:8088           # Gatus
curl -s -o /dev/null -w '%{http_code}' http://localhost:8090           # Beszel
curl -s -o /dev/null -w '%{http_code}' http://localhost:9120           # Hermes dashboard (0.0.0.0 bind, basic_auth → 302)
curl -s -o /dev/null -w '%{http_code}' http://localhost:8642/health    # Hermes gateway (host 포트매핑)
curl -s -o /dev/null -w '%{http_code}' http://localhost:3001           # Patchmon (server, docker-compose)
curl -s -o /dev/null -w '%{http_code}' http://localhost:10001          # Pulse (모니터링, docker-compose)

# 외부 접근 (Tailscale Serve HTTPS — brla.bun-bull.ts.net)
curl -sk -o /dev/null -w '%{http_code}' https://brla.bun-bull.ts.net/          # Homepage (443)
curl -sk -o /dev/null -w '%{http_code}' https://brla.bun-bull.ts.net:8080/     # code-server
curl -sk -o /dev/null -w '%{http_code}' https://brla.bun-bull.ts.net:8088/     # Gatus
curl -sk -o /dev/null -w '%{http_code}' https://brla.bun-bull.ts.net:8090/     # Beszel
curl -sk -o /dev/null -w '%{http_code}' https://brla.bun-bull.ts.net:9119/login  # Hermes dashboard (basic_auth 로그인 폼; 루트 /도 #58166 패치로 /login 폴백)
curl -sk -o /dev/null -w '%{http_code}' https://brla.bun-bull.ts.net:8443/       # Patchmon
curl -sk -o /dev/null -w '%{http_code}' https://brla.bun-bull.ts.net:10000/      # Pulse
curl -s -o /dev/null -w '%{http_code}' http://brla.bun-bull.ts.net:9117/health   # Jackett (tailnet IP HTTP 바인딩, Torznab API / Web UI)

# 개발 도구 검증 (brla, code-server 터미널)
mise --version && node -v && pnpm -v                                  # mise + Node.js 24 + pnpm
sops --version && age --version                                       # 시크릿 암호화 도구
claude --version                                                      # Claude Code (인증은 별도)
```

## Architecture

```mermaid
graph TD
  subgraph OCI[Oracle Cloud Infrastructure]
    subgraph VCN[VCN 10.210.0.0/16]
      IGW[Internet Gateway]
      SGW[Service Gateway]

      subgraph lt-subnet[lt-subnet 10.210.0.0/24]
        lt[AMD Micro lt - Ubuntu 24.04 - Tailscale Exit Node]
        lt-sl[lt-sl - SSH 22 - Tailscale 41641]
      end

      subgraph brla-subnet[brla-subnet 10.210.1.0/24]
        brla[ARM A1 brla - Ubuntu 24.04 ARM - Docker Compose]
        brla-sl[brla-sl - Tailscale 41641]
        BV[Block Volume 64GB - /data]
      end

      IGW --> lt-subnet
      IGW --> brla-subnet
      SGW --> brla-subnet
    end
  end

  Internet --> IGW
```

- **Provisioning**: OpenTofu(cloud-init으로 Tailscale 설치) → Ansible(Tailscale 네트워크로 전체 설정)
- **Secret Flow**: `.env.sops`(암호화, git 추적) → `sops -d` → `.env`(평문, `.gitignore`) → `setup.sh`가 `terraform.tfvars`와 OCI PEM 키 자동 생성
- **SOPS binary 모드**: `.env`에 PEM 키, 멀티라인 값 등 특수문자가 포함되어 `--input-type binary`로 인코딩 문제를 우회함
- **State Backend**: Cloudflare R2 (S3-compatible). 버킷(`terraform-state`)은 수동 생성
- **Hostnames**: `lt`(L-T, 조명 로봇), `brla`(BRL-A, 파라솔 로봇) — WALL-E 세계관
- **HTTPS**: Tailscale Serve 포트 기반 HTTPS 종단 (인증서 `/var/lib/tailscale/certs/`, `*.bun-bull.ts.net`) — Homepage(443), code-server(8080), Gatus(8088), Beszel(8090), Hermes dashboard(9119→9120, basic_auth), Patchmon(8443→3001), Pulse(10000→10001)
- **Region**: OCI `ap-chuncheon-1` (춘천)

## Key Variables

`terraform.tfvars`에 필요한 변수 (`.env`에서 자동 주입):

| 변수 | 출처 |
| :--- | :--- |
| `oci_tenancy_ocid` | OCI 콘솔 |
| `oci_user_ocid` | OCI 콘솔 |
| `oci_fingerprint` | OCI API 키 |
| `oci_private_key_path` | `.env` → PEM 추출 |
| `compartment_ocid` | OCI 콘솔 |
| `oci_region` | 기본값 `ap-chuncheon-1` |
| `tailscale_auth_key` | Tailscale |
| `ssh_public_key` | 로컬 SSH 공개키 |

## Notes

- `setup.sh`가 실행 후 `.env`를 자동 삭제함 → Ansible 재실행 시 `sops -d` 재복호화 필요
- `setup.sh`에서 `tofu init`/`tofu plan`/`tofu apply` 자동 실행 (전체 프로비저닝)
- `.env.local`은 SOPS 유틸리티 (함수 + alias: `dec`, `enc`, `load`). `source .env.local`로 로드. `setup.sh`도 내부적으로 호출
- 인프라 변경 후 스펙과 실제 코드 동기화 필수
- Ansible role 분리 원칙: apt → `packages`, mise 지원 도구 → `mise`, GitHub release 바이너리/아카이브 → `binary`, 설정/서비스 → 개별 role. 우선순위 apt > mise > pnpm/uv > binary. 새 도구는 설치 방식에 따라 배치

## Gotchas

- `.env.local`의 `dec`/`load`는 alias — Claude Code Bash(비대화형)에서 인식 안 됨. 직접 함수명 `sops-dec`, `sops-load` 또는 raw `sops -d` 명령 사용
- `.env.local` source 시 `SOPS_AGE_KEY_FILE="$(pwd)/keys.txt"` 강제 (사전 env override 무효) — age 키가 다른 경로(`~/.config/sops/age/keys.txt`)면 루트에 `keys.txt` 심볼릭 링크 필요
- 루트 `keys.txt`는 stale일 수 있음 (2026-09 확인: `.env.sops` recipient와 불일치) — `sops -d`가 "no identity matched"로 실패하면 `SOPS_AGE_KEY_FILE=~/.config/sops/age/keys.txt`로 복호화. 루트 keys.txt를 기본 경로 symlink로 교체 권장
- **Ansible + SOPS 실행**: Claude Code Bash는 각 호출이 독립 셸 → `source .env`와 `ansible-playbook`을 반드시 **단일 명령**으로 실행해야 `lookup('env', ...)`가 SOPS 복호화 값을 인식함. 분리 실행 시 환경변수가 유실되어 `.env`에 빈 값 기록 → 컨테이너 미기동
- cloud-init(`user_data`) 변경 시 OCI 인스턴스 재생성(destroy+recreate) → **Public IP 변경**. cloud-init은 최소화(Tailscale 설치만)하고 설정은 Ansible로 처리
- `OCI_PRIVATE_KEY` 환경변수가 OCI Terraform provider와 충돌 → `tofu` 명령 전 `unset OCI_PRIVATE_KEY` 필수
- Tailscale cert DNS명에 trailing dot 포함 (`brla.bun-bull.ts.net.`) → `rstrip('.')` 처리
- Tailscale 인증서 경로는 `/var/lib/tailscale/certs/` (not `/etc/tailscale/`)
- Ansible inventory: brla 접속 시 lt를 ProxyJump로 사용 (`-o ProxyJump=ubuntu@<lt_ip>`) — 단, 이는 공인 IP/OCI 서브넷 라우팅용 tofu 생성 inventory 한정
- `ansible/inventory/hosts.ini`는 gitignored + `tofu output -raw ansible_inventory_ini`로 생성. tofu(R2+OCI) 없이 hermes-only 배포 시 최소 inventory(`[brla]` + `brla ansible_user=ubuntu`)로 동작 — brla는 Tailscale MagicDNS로 직접 SSH 가능
- code-server 컨테이너는 ubuntu UID 1001과 매칭 (`user: "1001:1001"`) → 호스트에서 파일 조작 가능 (sudo 불필요)
- brla 컨테이너 포트는 항상 `127.0.0.1:<port>:<port>`로 바인딩. `tailscale serve`가 Tailscale IP에서 HTTPS 종단 후 `127.0.0.1:<port>`로 프록시. `0.0.0.0:<port>`(또는 `<port>:<port>`) 바인딩 시 tailscaled가 점유한 Tailscale IP 포트와 충돌 (`address already in use`)
- Hermes 환경변수는 `env_file: /data/hermes/.env`로 주입 (Ansible `env.j2` 템플릿이 생성, host config — 컨테이너 볼륨 `/data/hermes/data/` 밖). docker-compose `environment:` 불필요
- Hermes 컨테이너는 UID 10000으로 `/data/hermes/data` 소유권 변경 → 호스트에서 파일 조작 시 `sudo` 필요
- Hermes 데이터 구조: `/data/hermes/data/` (실제 데이터, 디렉토리 마운트), `/data/hermes/docker-compose.yml` (Ansible 생성)
- Hermes API server: `API_SERVER_KEY`(16자+ 필수 — 현재 이미지에서 16자 미만 시 api_server 기동 거부, gateway 8642 미동작), Dashboard: `HERMES_DASHBOARD_HOST=0.0.0.0` + `HERMES_DASHBOARD_PORT=9120` + basic_auth (`HERMES_DASHBOARD_BASIC_AUTH_USERNAME`/`_PASSWORD`, SOPS 관리)
- Hermes AI: Tailscale Aperture 경유, base URL `http://ai`, provider `custom:aperture`, model `dola-seed-2.0-lite`, `api_mode: anthropic_messages`
- Hermes `network_mode: host` (`http://ai` Tailscale Aperture 접근 위해). Dashboard는 `HERMES_DASHBOARD_HOST=0.0.0.0` + `PORT=9120`로 bind — 2026-06 hardening으로 non-loopback bind 시 auth provider 필수(`HERMES_DASHBOARD_INSECURE`는 no-op) → basic_auth 설정. `0.0.0.0` wildcard라 Host 검증 통과. tailscale serve `:9119 → http://127.0.0.1:9120` 프록시(HTTPS 종단). 접근: `https://brla.bun-bull.ts.net:9119` (basic_auth form 로그인)
- Hermes dashboard serve 외부 포트(9119)는 bind 포트(9120)와 **달라야 함** — hermes가 `0.0.0.0:9120`을 잡으면 tailscaled의 Tailscale IP:9120과 충돌 (`address already in use`). 같은 포트(9120/9120)를 쓰려면 hermes를 127.0.0.1로 해야 하나, 그럼 외부 hostname Host가 거부됨(400)
- Hermes dashboard Host 검증은 bind 주소에 **hardcoded (allowlist config 없음)** — `0.0.0.0`=모든 Host 허용, `127.0.0.1`=loopback Host만. 외부 hostname 접속엔 `0.0.0.0` 강제 (`--allowed-hosts` flag는 PR #37119 미출시, #34390 참조)
- Hermes dashboard 미인증 `/` → 302 → **500** (Hermes 버그 #58166: basic-auth-only + non-loopback bind 시 auto-SSO redirect가 `/auth/login?provider=basic`으로 빠져 `NotImplementedError`). **hermes role이 `files/patch_hermes_58166.py`로 `_auto_sso_response`에서 basic provider skip 패치 → `/`가 `/login`으로 폴백(200)**. 컨테이너 재생성 시마다 task가 재적용(영속). #58166 머지/릴리스(fix 포함 이미지) 시 패치 파일 + task 제거
- Hermes gateway(8642)는 Hermes 프로세스가 `127.0.0.1`에 직접 bind (health check용)
- Hermes role 실행 전 반드시 SOPS 복호화 + `.env` 로드 필요: `export SOPS_AGE_KEY_FILE=keys.txt && source .env`. 누락 시 `lookup('env', ...)`가 빈값 반환 → compose에 secret 누락 → gateway 미기동
- Hermes config: `_config_version: 26` 필수 (없으면 자동 마이그레이션으로 `key_env` 누락됨). `providers: {}` + `custom_providers` legacy 포맷 사용
- Hermes SSH: 컨테이너가 호스트의 `/data/hermes/ssh`(UID 10000, data 밖 — secret 분리)를 `/opt/data/home/.ssh`로 마운트하여 다른 Tailscale 호스트(axiom, eve, walle, lt, brla 등)에 SSH 접속. `ssh_config.j2`는 호스트 `/home/ubuntu/.ssh/config`에 배포, key는 Ansible이 `/data/hermes/ssh`로 복사(chown 10000). 기존 `/home/ubuntu/.ssh` 마운트는 UID 불일치로 제거
- Hermes Docker 볼륨: `/data/hermes/data:/opt/data` + `/data/hermes/ssh:/opt/data/home/.ssh` (디렉토리 마운트, rw, 오버레이). 컨테이너 `user: "10000:10000"` 고정 → 파일 owner 변질 없음
- Hermes Git 백업: `deuxksy/ai-brla` repo에 **일 1회** (03:10) 자동 백업. 호스트 root cron이 `flock -n /data/hermes/backup.lock docker exec hermes /opt/data/backup.sh` 실행 (컨테이너 UID 10000). SQLite online backup API → `gzip -9n` (state.db.sql.gz ≈ 39MB, GitHub 100MB 이하). `GITHUB_HERMES_TOKEN` env (docker-compose 주입, push 시점 transient). remote는 clean URL (`.git/config` token 잔존 없음). 복원: clone → `gunzip sql/*.sql.gz` → `python3 sqlite3 import`. 기존 4회/일 호스트 실행에서 전환 (`.git` 재초기화 + force push, archive tag 보존)
- SSH IdentitiesOnly: 글로벌 `IdentitiesOnly yes` + `IdentityFile ~/.ssh/id_ed25519` + `IdentityFile ~/.ssh/AI/id_ed25519` 로 해결. 별도 `ansible/ssh_config` 불필요
- Docker 로그 로테이션: `/etc/docker/daemon.json`으로 `max-size: 10m`, `max-file: 3`. **신규 컨테이너에만 적용** — 기존 컨테이너는 `docker compose down && up`으로 재생성 필요
- Docker data-root 이동 (Block Volume 활용): daemon.json `data-root=/data/docker` + containerd `config.toml` `root=/data/containerd`. 루트 볼륨(48G) 부담을 Block Volume(64G)으로 분리. systemd drop-in `RequiresMountsFor=/data`(`docker.service.d`/`containerd.service.d`)로 부팅 시 /data 마운트 후 데몬 시작 보장
- **containerd image store (Docker 29+ default)**: 이미지/레이어 데이터가 `/var/lib/docker`가 아닌 **`/var/lib/containerd`**에 저장됨. data-root만 `/data/docker`로 바꾸면 이미지 누락 → containerd root도 `/data/containerd`로 함께 이동 필수. docker role(tasks/main.yml)이 /data 마운트 → 디렉토리 생성 → containerd config → daemon.json 순서로 배치
- IP forwarding: cloud-init에서 제거, Ansible tailscale role에서만 설정. `tofu apply` 직후 Ansible을 즉시 실행해야 exit node 정상 동작
- zsh: ubuntu 기본 셸. code-server 터미널도 로그인 셸(zsh)을 따름
- sops: `binary` role에서 GitHub release 바이너리 (`/usr/local/bin/sops`) 설치. 최신 유지 시 `--extra-vars sops_force=true`
- sops binary 형식: `secrets/.env.sops`는 binary store(전체 평문을 단일 `data` ENC 블롭으로 암호화). `.env.local`의 `sops-dec`/`sops-enc`가 `--input-type binary --output-type binary`로 동작하므로 포맷 일치. 암호화 시 `.sops.yaml` path_regex(`^secrets/`) 매칭으로 age 키 자동 적용 (binary store는 self-describing이라 auto-detect도 정상 동작)
- SOPS .env.sops 값 편집 (추가/수정): 복호화 → 편집 → 재암호화 시 임시 평문 파일을 **반드시 `secrets/` 안**에 두어야 path_regex 매칭 (`/tmp/`면 "no matching creation rules found"). 기존 키는 `export KEY="value"` 형식이라 sed 교체 시 `^KEY=`가 아닌 `KEY=.*` 패턴 사용 (줄 시작이 `export `)
- sops stdin 재암호화: 임시 평문 파일 없이 `sops -e --input-type binary --output-type json --filename-override secrets/.env.sops /dev/stdin`으로 갱신. 이때 `.sops.yaml`의 `encrypted_regex`는 binary store에서 무시된다는 warning이 정상
- LinuxServer 계열(`PUID`/`PGID`)은 하드코딩 금지, `id -u/-g ubuntu`로 동적 조회 — UID `1000`은 `opc`라 고정 시 s6 `init-chown`이 `/data/<svc>/config` 소유권을 `opc`로 덮어씀 (jackett role)
- 단일 파일 bind mount 컨테이너(gatus 등)는 `copy`의 atomic rename으로 inode가 바뀌어도 이미지 변경이 없으면 `docker compose up -d`가 재생성하지 않음 → 설정 태스크를 `register`해 변경 시 `--force-recreate`
- Jackett 인덱서 시드 커밋 전 `Indexers/*.json`의 `type: hiddendata`(`cookieheader` 등)를 검사 — 세션 쿠키가 남으며, `id` 정확 일치 검사(`cookie`/`password`)는 누락시킴
- code-server 비밀번호: `CODE_SERVER_PASSWORD` (SOPS `.env.sops` 관리). docker-compose template가 `lookup('env', 'CODE_SERVER_PASSWORD')`로 주입, 기본 `changeme` fallback
- packages: apt 패키지 모음 (age, unzip, yazi apt 의존성 file/ffmpeg/7zip/jq/poppler/fd-find/ripgrep/zoxide/xclip/imagemagick) + fd symlink (fdfind→fd). 새 apt 도구는 이 role의 name 리스트에 추가
- binary: 바이너리/아카이브 모음 (sops, Hack Nerd Font). 새 바이너리/폰트 도구는 이 role에 추가
- mise: 사용자 범위 (`/home/ubuntu/.local/bin/mise`). Ansible은 non-login shell이라 `mise activate` 미동작 → role 내 모든 명령을 절대 경로로 호출. interactive shell용 활성화는 `.bashrc`/`.zshrc`에 추가하되, **`export PATH="$HOME/.local/bin:$PATH"`가 `eval "$(mise activate ...)"`보다 선행해야 함** — 그렇지 않으면 activate 시점에 `mise`를 PATH에서 못 찾아 `command not found: mise` (yazi 등 mise 도구 PATH 미인식). role이 activate를 `insertbefore: BOF`로, PATH export를 `insertbefore: 'mise activate'`로 배치하여 순서 보장
- Claude Code: native installer (`~/.local/bin/claude`, Node 불필요). 인증은 대화형 OAuth → ansible 범위 밖, code-server 터미널에서 `claude` 실행 후 사용자 직접 인증
- Homepage 설정은 BRL-A 전용으로 재구성됨 (Hermes, code-server 위젯). Gatus endpoint 설정은 heritage 참조
- Gatus/Beszel 런타임 데이터는 이전하지 않음. `/data/gatus/data`, `/data/beszel/data`, `/data/beszel/socket`에서 신규 시작
- Patchmon/Pulse: `/data/patchmon/`, `/data/pulse/`에 배포 (docker-compose). Docker named volume(`patchmon_postgres_data`, `patchmon_redis_data`, `pulse_pulse_data`) 사용 → 데이터는 `/data/docker/volumes/`에 저장 (Block Volume). compose `name:` 명시로 컨테이너 재생성/위치 이동 시에도 같은 volume 재사용 (데이터 보존)
- Patchmon .env: SOPS `PATCHMON_` 접두어 13개 키 관리. `env.j2`가 `lookup('env', 'PATCHMON_*')`로 .env 생성 (최초 1회). pulse는 env_file 없이 compose `environment:`로 직접 설정 (비밀값 없음)
- 라우팅: Tailscale Serve 포트 기반 — Homepage(443→3000), code-server(8080), Gatus(8088), Beszel(8090), Hermes dashboard(9119→9120, basic_auth), Patchmon(8443→3001), Pulse(10000→10001)
- Docker `proxy` 네트워크는 컨테이너 간 통신용 (Tailscale Serve는 호스트 `127.0.0.1` 포트로 라우팅)
- 새 Beszel 계정은 SOPS의 `HOMEPAGE_VAR_BESZEL_USERNAME`/`HOMEPAGE_VAR_BESZEL_PASSWORD`와 일치해야 Homepage 위젯이 동작
- 라우팅은 Tailscale Serve가 담당. 매 배포 시 `tailscale serve reset` 후 각 포트 재등록 (tailscale role)
- Tailscale 인증서 발급(`tailscale cert`)은 유지 — Tailscale Serve가 TLS termination에 사용
- Homepage `HOMEPAGE_ALLOWED_HOSTS`: 도메인만 지정 (예: `brla.bun-bull.ts.net`). 포트 번호 불필요
- Homepage Calendar/Agenda 위젯: `view: agenda`에서도 `integrations:`에 ical URL을 명시해야 이벤트 표시됨. 빈 `integrations:`는 동작 안 함
- homepage 설정 yaml의 `{{HOMEPAGE_VAR_*}}`는 순수 YAML 파서에서 unhashable key 에러 — 검증 시 `{{...}}`를 placeholder 치환 후 `yaml.safe_load`로 구조 확인
- gluetun(Surfshark) + FlareSolverr:
  - `playbook-brla.yml`의 `gluetun_server_countries` 수정 + homepage label(`services.yaml` Network 그룹) 동기화 후 brla 재배포. `docker restart`는 env 미반영 — `docker compose up -d`(recreate) 필요. WG 키는 전 지역 공통이라 config 재발급 불필요. 후보 국가는 `docker-compose.yml.j2` 주석 참조
  - **Gluetun vs FlareSolverr 계층 분리**: Gluetun은 네트워크/L3-L4/L7 프록시 계층(WireGuard 터널, 싱가포르 IP, 포트 8888 HTTP 프록시)으로 ISP/지역 차단 우회. FlareSolverr는 애플리케이션/L7 브라우저 계층(Chromium, 포트 8191)으로 Cloudflare JS challenge/봇 감지 통과.
  - **협동 및 IP 바인딩**: FlareSolverr가 `http://gluetun:8888`을 egress 프록시로 사용하여 challenge를 풀고 `cf_clearance` 쿠키를 발급받음. Cloudflare 쿠키는 Egress IP와 1:1 바인딩되므로, 클라이언트(Meridian-X 등)도 동일한 Gluetun 프록시를 통해 바이너리(.torrent)를 다운로드해야 함.
- `playbook-hermes-only.yml`은 POSIX ACL fallback(acl 패키지 + `/data/git` root:root 0770 + setfacl UID 1001/10000 rwx + default ACL)을 포함 — docker role을 거치지 않고 hermes role만 단독 실행해도 `/data/git` 공유 권한 보장. `/data/git` 디렉토리 자체는 hermes role이 `git init` 시 자동 생성
- POSIX ACL은 `ansible.posix.acl` 모듈이 아닌 `setfacl` command로 적용 (docker role acl task; `playbook-hermes-only.yml` fallback 동일) — 모듈 두 가지 결함: (1) `default(no)`의 `no`가 Jinja2 undefined 변수 (→ `default(false)` 우회 가능), (2) `recursive: yes` 시 내부 `state=query` 충돌 (`'recursive' MUST NOT be set when 'state=query'`). `setfacl -R -m u:UID:rwx -m d:u:UID:rwx` 한 명령으로 recursive(기존 파일)+default ACL(신규 파일 상속) 동시 처리. `-m`은 멱등(동일 ACL이면 no-op) → `changed_when: false`
- Ansible ad-hoc 명령 실행 시 inventory 경로 명시 필수: `ansible -i ansible/inventory/hosts.ini brla ...`. 프로젝트 루트에서 실행하면 auto-discovery 안 됨
- `playbook-brla.yml`는 모든 role에 `tags: <role명>` 부여됨 → `--tags <role>` 선택 실행 가능 (예: homepage만 재배포). Hermes 단독 배포는 ACL fallback 포함 `playbook-hermes-only.yml` 사용
- SOPS `.env` 편집 후 라인마다 `export ` prefix 유지 확인 — 유실 시 셸 변수만 설정되고 자식 프로세스(ansible `lookup('env')`)에 전달 안 됨. `${VAR:+SET}`는 셸 변수 기반으로 기만적이므로 `source .env && printenv KEY`로 검증. 2026-09 발견: 32개 라인 prefix 유실로 homepage guard 실패
- yazi + CLI 도구 (playbook-cli-tools.yml): 우선순위 apt > mise > binary. apt 충분히 최신인 fd/rg/zoxide/7zip/jq/poppler/ffmpeg/xclip/imagemagick/file은 apt(packages); apt 구버전(fzf 0.44 < yazi 0.53+ 요구)/미지원(yazi)은 `mise use -g`(aqua 백엔드, mise role). apt fzf는 제거 후 mise로 교체. code-server interactive zsh에서 yazi/fzf 실행 시 `~/.local/bin` PATH export가 `mise activate`보다 선행해야 mise function 로드 → yazi PATH 인식
- Docker APT repo: `deb822_repository` 사용 (apt_repository/apt_key는 ansible-core 2.25 제거 + trusted.gpg deprecation). keyring `/etc/apt/keyrings/docker.asc` + signed-by. **apt_repository filename 미지정 시 `download_docker_com_linux_ubuntu.list` 자동 생성** → deb822 전환 시 이 파일과 `docker.list` 모두 제거 (안 하면 Signed-By 충돌). deb822는 cache 자동 갱신 안 함 → register 결과로 `when` 조건
- Hack Nerd Font: binary role, `/usr/share/fonts/nerd-fonts/` (apt/mise 미지원 → 직접 zip). unarchive zip에 `unzip` 필요 (packages에 포함)
- fd symlink: Ubuntu `fd-find` 패키지는 `fdfind` 명령 → yazi는 `fd` 기대 → `/usr/local/bin/fd → /usr/bin/fdfind` symlink (packages role)
- resvg: mise aqua 백엔드가 linux/arm64 미지원 (darwin/windows/amd64만). cargo 백엔드는 rust toolchain 추가 필요 → SVG preview(옵션)라 생략
- 결합점 (다중 파일 참조 값, 변경 시 동기화 필수):
  - **디바이스/볼륨**: `/dev/oracleoci/oraclevdb` (storage.tf, docker role), Docker data-root `/data/docker` + containerd root `/data/containerd` (docker role daemon.json/config.toml, systemd drop-in)
  - **서비스 포트**:
    - Tailscale Serve HTTPS (compose 127.0.0.1 종단): homepage `3000`/`443`, code-server `8080`, gatus `8088`, beszel `8090`, hermes dashboard `9120`/`9119`, gateway `8642`(host 모드, Hermes 프로세스가 `0.0.0.0:9120` + `127.0.0.1:8642` 직접 bind), patchmon `3001`/`8443`, pulse `10001`/`10000`
    - Tailnet IP 바인딩 (프록시/API): gluetun `8888` (HTTP 프록시), flaresolverr `8191` (Cloudflare Solver API)
  - **Docker 이미지명**: compose 파일, `playbook-ops.yml` docker-update tag
  - **호스트명/CIDR**: `lt`/`brla` (variables.tf, cloud-init, playbook), `10.210.1.0/24` (variables.tf, cloud-init, playbook)
  - **UID/GID**: `1001`(code-server)/`10000`(hermes) (compose user, tasks). 공유는 GID가 아닌 **POSIX ACL(UID 기반)**로 처리 — gitshare 그룹(GID 10001)/setgid 방식은 제거됨
  - **공유 디렉토리**: `/data/git` root:root `0770` + **POSIX ACL** — setfacl로 UID 1001(code-server)/10000(hermes)에 rwx + default ACL 상속(새 파일/디렉토리 자동 상속) (docker role acl task; `playbook-hermes-only.yml` fallback 동일). 호스트 유저 `hermes`(UID 10000) system 등록 — 컨테이너 UID와 동일, 보조 그룹 불필요 (hermes role user task); code-server는 호스트 ubuntu(UID 1001) 그대로 사용(별도 유저 없음). `git init --shared=group` 제거 — default ACL이 권한 상속하므로 shared 불필요
  - **Tailscale**: `41641/UDP` (vcn.tf Security List)

## Directory Structure

```
opentofu/                # OpenTofu
├── backend.tf           # Cloudflare R2 state backend
├── provider.tf          # OCI provider
├── variables.tf         # 변수 선언
├── data.tf              # Ubuntu 24.04 이미지 조회 (AMD/ARM)
├── vcn.tf               # VCN, Subnets, Security Lists, Gateway
├── compute.tf           # AMD Micro (lt) + ARM A1 (brla)
├── storage.tf           # Block Volume 64GB + Attachment
├── outputs.tf           # Ansible inventory, output values
├── cloud-init-lt.yaml   # lt: Tailscale + exit node
└── cloud-init-brla.yaml # brla: Tailscale

ansible/                 # Ansible
├── ansible.cfg
├── inventory/hosts.ini  # tofu output으로 자동 생성
├── playbook-lt.yml      # lt: Tailscale exit node
├── playbook-brla.yml    # brla: Docker + packages + binary + zsh + mise + claude-code + code-server + homepage + gatus + beszel + Hermes + patchmon + pulse
├── playbook-hermes-only.yml # brla: Hermes 단독 배포 (/data 마운트 검증 + POSIX ACL fallback + hermes role만 실행)
├── playbook-cli-tools.yml # brla: CLI 도구 (docker/packages/binary/mise, SOPS 불필요)
├── playbook-ops.yml     # 운영 관리 (reboot, update, health check)
└── roles/
    ├── tailscale/       # exit node, IP forwarding, HTTPS cert 발급, Serve 포트 기반 라우팅
    ├── docker/          # Docker Engine + Compose, /data 마운트, data-root=/data/docker + containerd root=/data/containerd, systemd drop-in RequiresMountsFor=/data
    ├── packages/        # apt 패키지 모음 (age, unzip, yazi apt 의존성) + fd symlink (fdfind→fd)
    ├── binary/          # 바이너리/아카이브 모음 (sops, Hack Nerd Font)
    ├── zsh/             # zsh + oh-my-zsh + ubuntu 기본 셸 전환
    ├── mise/            # mise + Node.js LTS 24 + pnpm + yazi/fzf (apt 구버전/미지원 도구, aqua 백엔드)
    ├── claude-code/     # Claude Code CLI (native installer, Node 불필요)
    ├── code-server/     # codercom/code-server:latest (user 1001:1001)
    ├── homepage/        # BRL-A 전용 Homepage 설정 (Info, Monitoring, AI, Development)
    ├── gatus/           # Heritage endpoint 설정 복사본, 신규 이력 DB
    ├── beszel/          # 신규 Beszel Hub (container_name: beszel-hub)
    ├── patchmon/        # ghcr.io/patchmon/patchmon-server:latest + postgres + redis (docker-compose, named volume)
    ├── pulse/           # rcourtman/pulse:latest (docker-compose, named volume)
    └── hermes/          # nousresearch/hermes-agent:latest, gateway run (network_mode: host)
        ├── files/gitignore          # 백업 제외 규칙
        ├── files/patch_hermes_58166.py  # #58166 우회 패치 (basic provider auto-SSO skip → /login 폴백)
        ├── templates/backup.sh.j2   # Git 백업 스크립트 (cron 실행)
        ├── templates/config.yaml.j2 # Hermes AI provider/model 설정 (Aperture, dola-seed-2.0-lite)
        ├── templates/docker-compose.yml.j2  # Ansible 생성
        ├── templates/env.j2         # Hermes 환경변수
        ├── templates/sgptrc.j2      # shell-gpt 설정
        └── templates/ssh_config.j2  # 호스트 SSH config (Tailscale 호스트 접속용)

.claude/settings.json   # Claude Code hook — ansible YAML/tofu .tf 편집 시 syntax-check/fmt 자동 실행
.claude/skills/          # Claude Code 스킬
├── deploy-infra/SKILL.md       # 전체 배포 파이프라인
├── tailscale-serve-sync/SKILL.md # Tailscale Serve 라우팅 동기화
├── update-service/SKILL.md     # 개별 서비스 업데이트
├── add-ansible-role/SKILL.md   # role 추가 워크플로우 (설치 방식별 배치)
├── cross-verify/SKILL.md       # 교차 검증 (Ansible syntax-check + tofu fmt)
├── docker-maintenance/SKILL.md # Docker 정리 (prune, 볼륨 조회)
└── verify-infra/SKILL.md       # 인프라 상태 검증

.claude/agents/          # Claude Code 서브에이전트
├── ansible-role-reviewer.md  # role 변경사항 품질 검증 (멱등성, become_user, non-login shell)
├── infra-reviewer.md         # 인프라 관점 리뷰 (보안/비용/가용성)
└── tofu-plan-reviewer.md     # tofu plan 파괴적 변경 감지 (재생성, IP 변경, 리소스 삭제)
```
