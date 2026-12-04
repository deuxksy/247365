# Jackett on BRL-A Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** OCI ARM64 호스트 `brla`에 독립 Ansible role(`jackett`)로 Jackett을 선언적 배포하고, `gluetun`/`flaresolverr` 내부망 및 `gatus`/`homepage` 모니터링에 연동한다.

**Architecture:** `ansible/roles/jackett/`를 신설해 `/data/jackett/docker-compose.yml`에서 `lscr.io/linuxserver/jackett:latest`를 외부 Docker `proxy` 네트워크에 연결하고 tailnet IPv4 `:9117`에만 바인딩한다. `ServerConfig.json`과 공개 인덱서 6개는 `force: false`로 초기 시드해 재구축 시 수동 작업을 없애고 운영 중 Web UI 변경을 보존한다.

**Tech Stack:** Ansible, Docker Compose, LinuxServer Jackett (`arm64`), Tailscale, SOPS + age, Gatus, Homepage.

**Spec:** `docs/superpowers/specs/2026-12-04-jackett-brla-design.md`

## Global Constraints

- 호스트: `brla` (OCI ARM A1, `arm64`, 유저 `ubuntu`, UID/GID `1000`).
- 이미지: `lscr.io/linuxserver/jackett:latest`, 컨테이너명 `jackett`, `restart: unless-stopped`.
- 포트 바인딩: `{{ jackett_ts_ip.stdout }}:9117:9117` (tailnet IPv4 전용, `0.0.0.0` 바인딩 금지).
- 네트워크: 외부 Docker 네트워크 `proxy` 사용 (`playbook-brla.yml`에서 `gluetun` role 이후 배치).
- `ServerConfig.json` 고정값: `AllowExternal: true`, `ProxyType: 0` (HTTP), `ProxyUrl: "gluetun"`, `ProxyPort: 8888`, `FlareSolverrUrl: "http://flaresolverr:8191"`, `FlareSolverrMaxTimeout: 55000`, `APIKey: {{ lookup('env', 'JACKETT_API_KEY') | to_json }}`.
- 시드 파일(`ServerConfig.json`, `Indexers/*.json`)은 반드시 `force: false`로 배포해 재실행 시 Web UI 변경분과 `InstanceId`를 보존한다.
- 시크릿 평문 커밋 금지: `JACKETT_API_KEY`는 `secrets/.env.sops`로만 관리하고 Ansible assert에 `no_log: true` 적용.
- 검증 필수: 완료 전 `ansible-playbook playbook-brla.yml --syntax-check` 통과.

## Review Focus

- `JACKETT_API_KEY` 미설정 상태에서 role 실행 → 컨테이너 기동 전 `assert`가 실패하며 `no_log: true`로 키 값을 출력하지 않아야 함 (Task 1 검증).
- `ServerConfig.json`이 이미 있는 호스트에서 `--tags jackett` 재실행 → `force: false`로 기존 `InstanceId`/설정이 변경되지 않아야 함 (Task 1, Task 3 검증).
- `APIKey`에 JSON 특수문자가 포함된 경우 → Jinja2 `| to_json` 필터로 항상 유효한 JSON을 생성해야 함 (Task 1 검증).
- `proxy` 네트워크가 없는 상태에서 `--tags jackett` 단독 실행 → `docker network inspect proxy` 사전 확인으로 명확한 실패 메시지를 내야 함 (Task 1).
- 공개 인덱서 시드에 빈 잔여 파일(`1337x.json` 등 `[]`)이나 민감값(`cookie`/`password`/`apikey`)이 혼입됨 → 6개 활성 파일만 복사하고 스크립트로 non-empty 및 민감값 부재를 검증해야 함 (Task 1 검증).

---

## File Structure

- Create: `ansible/roles/jackett/tasks/main.yml` — 디렉토리 생성, `JACKETT_API_KEY`·`proxy` 네트워크 검증, Tailscale IP 조회, `ServerConfig.json`·인덱서 초기 시드(`force: false`), compose 배포 및 기동.
- Create: `ansible/roles/jackett/templates/docker-compose.yml.j2` — `jackett` 서비스 정의 (`proxy` 네트워크, tailnet IP `:9117` 바인딩, `/data/jackett/config:/config`).
- Create: `ansible/roles/jackett/templates/ServerConfig.json.j2` — 초기 `ServerConfig.json` 템플릿(`APIKey`, `gluetun:8888`, `flaresolverr:8191`).
- Create: `ansible/roles/jackett/files/indexers/{pornotorrent,pussytorrents,sukebeinyaasi,thepiratebay,u3c3,xxxclub}.json` — 공개 인덱서 6개 시드 파일.
- Modify: `ansible/playbook-brla.yml` — `gluetun` role 직후 `jackett` role 추가 (`tags: jackett`).
- Modify: `ansible/roles/gatus/files/config.yaml` — `BRL-A Infrastructure` 그룹에 `Jackett` (`http://jackett:9117/health`) 추가.
- Modify: `ansible/roles/homepage/files/config/services.yaml` — `Network` 그룹의 `Gluetun` 아래에 `Jackett` 카드 추가.
- Modify (operator): `secrets/.env.sops` — `JACKETT_API_KEY` 항목 추가 (sops 암호화).

---

### Task 1: `jackett` Ansible Role 및 `playbook-brla.yml` 등록

**Files:**
- Create: `ansible/roles/jackett/tasks/main.yml`
- Create: `ansible/roles/jackett/templates/docker-compose.yml.j2`
- Create: `ansible/roles/jackett/templates/ServerConfig.json.j2`
- Create: `ansible/roles/jackett/files/indexers/pornotorrent.json`
- Create: `ansible/roles/jackett/files/indexers/pussytorrents.json`
- Create: `ansible/roles/jackett/files/indexers/sukebeinyaasi.json`
- Create: `ansible/roles/jackett/files/indexers/thepiratebay.json`
- Create: `ansible/roles/jackett/files/indexers/u3c3.json`
- Create: `ansible/roles/jackett/files/indexers/xxxclub.json`
- Modify: `ansible/playbook-brla.yml:38-43`

**Interfaces:**
- Consumes: 외부 Docker 네트워크 `proxy` (`docker`/`gluetun` role에서 선행 생성), 내부 서비스 `gluetun:8888` 및 `http://flaresolverr:8191`, 환경변수 `JACKETT_API_KEY`.
- Produces: `proxy` 네트워크 내부 DNS `jackett:9117` (`GET /health` → HTTP 200), tailnet 인터페이스 `http://<brla-ts-ip>:9117` (Torznab API 및 Web UI).

- [ ] **Step 1: 로컬 활성 공개 인덱서 6개를 role 디렉토리로 복사하고 위생 검증**

로컬 `/Users/crong/jackett-data/Jackett/Indexers/`에서 활성 6개 파일(`pornotorrent.json`, `pussytorrents.json`, `sukebeinyaasi.json`, `thepiratebay.json`, `u3c3.json`, `xxxclub.json`)만 `ansible/roles/jackett/files/indexers/`로 복사한다(빈 파일 `1337x.json`, `pornrips.json`, `xxxtor.json` 및 `*.bak` 제외).

검증 실행:

```bash
python3 -c "
import glob, json, os
files = sorted(glob.glob('ansible/roles/jackett/files/indexers/*.json'))
assert len(files) == 6, f'expected 6, got {len(files)}'
for p in files:
    data = json.load(open(p))
    assert isinstance(data, list) and len(data) > 0, f'empty indexer: {p}'
    for entry in data:
        if entry.get('id') in ('cookie', 'password', 'apikey', 'username'):
            assert not entry.get('value'), f'secret present in {p}: {entry[\"id\"]}'
print('OK:', [os.path.basename(f) for f in files])
"
```

Expected: `OK: ['pornotorrent.json', 'pussytorrents.json', 'sukebeinyaasi.json', 'thepiratebay.json', 'u3c3.json', 'xxxclub.json']`

- [ ] **Step 2: `ansible/roles/jackett/templates/docker-compose.yml.j2` 작성**

`ansible/roles/gluetun/templates/docker-compose.yml.j2` 관례를 따라 작성한다:
- `services.jackett.image`: `lscr.io/linuxserver/jackett:latest`
- `container_name`: `jackett`, `restart: unless-stopped`
- `ports`: `["{{ jackett_ts_ip.stdout }}:9117:9117"]`
- `environment`: `PUID: "1000"`, `PGID: "1000"`, `TZ: Asia/Seoul`, `AUTO_UPDATE: "true"`
- `volumes`: `["/data/jackett/config:/config"]`
- `networks`: `[proxy]` (`networks.proxy.external: true`)

- [ ] **Step 3: `ansible/roles/jackett/templates/ServerConfig.json.j2` 작성**

로컬 `ServerConfig.json` 스키마를 기준으로 초기 시드 JSON을 정의한다:
- `Port`: `9117`, `LocalBindAddress`: `"127.0.0.1"`, `AllowExternal`: `true`, `AllowCORS`: `false`
- `APIKey`: `{{ lookup('env', 'JACKETT_API_KEY') | to_json }}`
- `FlareSolverrUrl`: `"http://flaresolverr:8191"`, `FlareSolverrMaxTimeout`: `55000`
- `ProxyType`: `0`, `ProxyUrl`: `"gluetun"`, `ProxyPort`: `8888`, `ProxyIsAnonymous`: `true`
- `CacheEnabled`: `true`, `CacheTtl`: `2100`, `CacheMaxResultsPerIndexer`: `1000`
- `UpdateDisabled`: `false`, `UpdatePrerelease`: `false`

- [ ] **Step 4: `ansible/roles/jackett/tasks/main.yml` 작성**

다음 순서로 태스크를 구성한다(`gluetun/tasks/main.yml` 스타일 준수):
1. `JACKETT_API_KEY` 존재 확인 (`ansible.builtin.assert`, `no_log: true`).
2. `docker network inspect proxy` 사전 확인(`changed_when: false`, 실패 시 `gluetun`/`docker` role 선행 필요 안내).
3. 디렉토리 생성: `/data/jackett`, `/data/jackett/config/Jackett`, `/data/jackett/config/Jackett/Indexers` (`owner: ubuntu`, `group: ubuntu`, `mode: "0755"`).
4. `tailscale ip -4` 실행 (`register: jackett_ts_ip`, `changed_when: false`).
5. `ServerConfig.json.j2` → `/data/jackett/config/Jackett/ServerConfig.json` (`force: false`, `owner: ubuntu`, `group: ubuntu`, `mode: "0600"`).
6. `files/indexers/` → `/data/jackett/config/Jackett/Indexers/` (`ansible.builtin.copy`, `force: false`, `owner: ubuntu`, `group: ubuntu`, `mode: "0644"`).
7. `docker-compose.yml.j2` → `/data/jackett/docker-compose.yml` (`owner: ubuntu`, `group: ubuntu`, `mode: "0600"`).
8. `docker pull lscr.io/linuxserver/jackett:latest` 및 `docker compose up -d` (`chdir: /data/jackett`).

- [ ] **Step 5: `ansible/playbook-brla.yml`에 `jackett` role 등록**

`gluetun` role 블록 직후에 추가한다:

```yaml
    - role: jackett
      tags: jackett
```

- [ ] **Step 6: 템플릿 렌더링 및 Ansible 구문 검증 실행**

Run (from `/Users/crong/git/247365/ansible`):

```bash
ansible-playbook playbook-brla.yml --syntax-check
python3 -c "
import json, yaml
from jinja2 import Environment, Template

env = Environment()
env.filters['to_json'] = json.dumps
# lookup('env', ...) 대체해 특수문자 포함 키 JSON 유효성 검증
src = open('roles/jackett/templates/ServerConfig.json.j2').read().replace(\"lookup('env', 'JACKETT_API_KEY')\", 'api_key')
rendered = env.from_string(src).render(api_key='test\"key\\\\123')
cfg = json.loads(rendered)
assert cfg['APIKey'] == 'test\"key\\\\123'
assert cfg['ProxyType'] == 0 and cfg['ProxyUrl'] == 'gluetun' and cfg['ProxyPort'] == 8888
assert cfg['FlareSolverrUrl'] == 'http://flaresolverr:8191'
assert cfg['AllowExternal'] is True

t_dc = Template(open('roles/jackett/templates/docker-compose.yml.j2').read())
dc = yaml.safe_load(t_dc.render(jackett_ts_ip={'stdout': '100.64.0.10'}))
ports = dc['services']['jackett']['ports']
assert ports == ['100.64.0.10:9117:9117'], f'unexpected ports: {ports}'
assert dc['networks']['proxy']['external'] is True
print('Template validation OK')
"
```

Expected: `playbook: playbook-brla.yml` 및 `Template validation OK`.

- [ ] **Step 7: 커밋 (사용자 승인 후)**

```bash
git add ansible/roles/jackett ansible/playbook-brla.yml
git commit -m "feat(brla): jackett Ansible role 및 선언적 초기 시드 추가"
```

---

### Task 2: 모니터링 연동 (`gatus` + `homepage`)

**Files:**
- Modify: `ansible/roles/gatus/files/config.yaml:12-26`
- Modify: `ansible/roles/homepage/files/config/services.yaml:80-100`

**Interfaces:**
- Consumes: Task 1이 `proxy` 네트워크에 노출하는 `http://jackett:9117/health` 및 컨테이너명 `jackett`.
- Produces: Gatus 업타임 체크 항목 `Jackett`, Homepage `Network` 섹션의 `Jackett` 카드.

- [ ] **Step 1: `ansible/roles/gatus/files/config.yaml`에 Jackett 엔드포인트 추가**

`BRL-A Infrastructure` 그룹(`Beszel` 항목 뒤)에 추가한다:
- `name`: `Jackett`
- `group`: `BRL-A Infrastructure`
- `url`: `"http://jackett:9117/health"`
- `interval`: `1m`
- `conditions`: `["[STATUS] == 200"]`

- [ ] **Step 2: `ansible/roles/homepage/files/config/services.yaml`에 Jackett 카드 추가**

`Network` 그룹(`Gluetun` 항목 뒤)에 추가한다:
- 이름: `Jackett`
- `label`: `"Torznab Indexer Proxy"`
- `icon`: `jackett.png`
- `href`: `http://brla.bun-bull.ts.net:9117`
- `server`: `my-docker`
- `container`: `jackett`

- [ ] **Step 3: YAML 구문 및 Ansible 문법 검증**

Run (from `/Users/crong/git/247365/ansible`):

```bash
python3 -c "
import yaml
g = yaml.safe_load(open('roles/gatus/files/config.yaml'))
ep = [e for e in g['endpoints'] if e['name'] == 'Jackett']
assert len(ep) == 1 and ep[0]['url'] == 'http://jackett:9117/health'
raw = open('roles/homepage/files/config/services.yaml').read()
assert 'container: jackett' in raw and 'http://brla.bun-bull.ts.net:9117' in raw
print('Monitoring config validation OK')
"
ansible-playbook playbook-brla.yml --syntax-check
```

Expected: `Monitoring config validation OK` 및 `playbook: playbook-brla.yml`.

- [ ] **Step 4: 커밋 (사용자 승인 후)**

```bash
git add ansible/roles/gatus/files/config.yaml ansible/roles/homepage/files/config/services.yaml
git commit -m "feat(brla): gatus 및 homepage에 jackett 모니터링 연동"
```

---

### Task 3: 시크릿 등록, `brla` 배포 및 스모크·멱등성 검증

**Files:**
- Modify: `secrets/.env.sops` (SOPS 암호화 편집)

**Interfaces:**
- Consumes: Task 1, Task 2의 Ansible role 및 로컬 `/Users/crong/jackett-data/Jackett/ServerConfig.json`의 `APIKey`.
- Produces: `brla`에서 상시 실행 중인 Jackett (`http://brla.bun-bull.ts.net:9117`).

- [ ] **Step 1: `secrets/.env.sops`에 `JACKETT_API_KEY` 추가**

로컬 Jackett과 키를 통일하면 `Meridian-X` fallback 시 별도 키 관리가 불필요하다. SOPS로 `secrets/.env.sops`를 편집해 `JACKETT_API_KEY=<key>`를 추가한다(평문 `.env` 커밋 금지).

- [ ] **Step 2: `brla`에 태그 지정 배포 실행 (사용자 확인 후)**

Run (from `/Users/crong/git/247365/ansible`, sops 복호화 환경변수 로드 후):

```bash
set -a && source <(sops -d ../secrets/.env.sops) && set +a
ansible-playbook playbook-brla.yml --tags jackett,gatus,homepage
```

Expected: `failed=0`, `jackett` 컨테이너 `Up`.

- [ ] **Step 3: 헬스체크, 포트 바인딩, Torznab 검색 및 멱등성 검증**

Run:

```bash
# 1) tailnet 헬스체크
curl -fsS http://brla.bun-bull.ts.net:9117/health

# 2) 포트 바인딩 검증 (0.0.0.0 미노출 확인)
ssh brla "ss -tlnp | grep 9117"

# 3) Torznab caps API 검증
curl -fsS "http://brla.bun-bull.ts.net:9117/api/v2.0/indexers/all/results/torznab/api?apikey=${JACKETT_API_KEY}&t=caps" | head -n 5

# 4) 멱등성 검증: 재실행 시 기존 ServerConfig.json의 InstanceId 보존 확인
BEFORE=$(ssh brla "python3 -c 'import json; print(json.load(open(\"/data/jackett/config/Jackett/ServerConfig.json\")).get(\"InstanceId\"))'")
ansible-playbook playbook-brla.yml --tags jackett
AFTER=$(ssh brla "python3 -c 'import json; print(json.load(open(\"/data/jackett/config/Jackett/ServerConfig.json\")).get(\"InstanceId\"))'")
test "$BEFORE" = "$AFTER" && echo "Idempotency OK: $AFTER"
```

Expected:
- `/health` → `{"status":"OK"}`
- `ss -tlnp` → `<tailscale-ip>:9117`만 표시 (`0.0.0.0:9117` 또는 `*:9117` 없음)
- Torznab `t=caps` → `<?xml ...><caps>` 응답
- `Idempotency OK` 출력 (`InstanceId` 동일)
