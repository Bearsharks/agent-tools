# MemSearch 병렬 CLI 검색 가이드

이 문서는 `memsearch` CLI 검색을 병렬로 실행하기 위한 설정 가이드입니다.

핵심은 병렬 실행 시 공유되는 무거운 구성요소를 별도 로컬 서버로 분리하는 것입니다.

- 벡터 저장소/검색: Milvus Server
- 임베딩: Ollama Server + BGE-M3

목표 구조:

```text
여러 agent 또는 shell job
  -> uv run --extra ollama memsearch ...
      -> Ollama Server, bge-m3
      -> Milvus Server
```

## 왜 필요한가

`memsearch`의 기본 Milvus backend는 Milvus Lite입니다.

```text
~/.memsearch/milvus.db
```

Milvus Lite는 로컬 파일 기반입니다. 단일 프로세스에서 간단히 사용할 때는 충분하지만, 여러 CLI 프로세스가 동시에 같은 DB 파일을 열면 파일 lock 문제가 발생할 수 있습니다.

실제로 병렬 검색 중 다음 에러가 재현됐습니다.

```text
Open ~/.memsearch/milvus.db failed, the file has been opened by another program
Milvus error (code 1): Open local milvus failed
```

Milvus Server는 별도 DB 서버 프로세스로 실행되므로 여러 CLI 프로세스가 동시에 접속할 수 있습니다.

Ollama는 BGE-M3 임베딩 모델을 별도 장기 실행 서버에 올려둡니다. 따라서 CLI 호출마다 in-process 로컬 임베딩 모델을 새로 로드하지 않아도 됩니다.

## 전제 조건

- Docker Desktop 또는 Docker Engine + Docker Compose
- Ollama
- `uv`
- 이 repository

별도 안내가 없으면 명령은 `mem` 패키지 디렉터리에서 실행합니다.

```bash
cd /Users/joseongbynn/Projects/oh-my-lmt/mem
```

## 1. Ollama와 BGE-M3 준비

Ollama가 없다면 먼저 설치합니다.

```text
https://docs.ollama.com/macos
```

BGE-M3 모델을 받습니다.

```bash
ollama pull bge-m3
```

Ollama 서버가 실행 중인지 확인합니다. macOS에서는 Ollama 앱을 실행하면 보통 서버가 같이 시작됩니다. 직접 실행하려면:

```bash
ollama serve
```

확인:

```bash
curl http://localhost:11434/api/tags
```

정상이라면 응답에 `bge-m3:latest`가 포함됩니다.

## 2. Milvus Server 실행

로컬 Docker Compose 파일을 사용합니다.

```bash
cd /Users/joseongbynn/Projects/oh-my-lmt/infra/milvus
docker compose up -d
```

컨테이너 상태 확인:

```bash
docker compose ps
```

기대 컨테이너:

```text
milvus-etcd
milvus-minio
milvus-standalone
```

Milvus health 확인:

```bash
curl http://localhost:9091/healthz
```

기대 응답:

```text
OK
```

Milvus Server endpoint:

```text
http://localhost:19530
```

## 3. memsearch 설정 변경

`mem` 디렉터리로 이동합니다.

```bash
cd /Users/joseongbynn/Projects/oh-my-lmt/mem
```

임베딩 provider를 Ollama로 설정합니다.

```bash
uv run --extra ollama memsearch config set embedding.provider ollama
uv run --extra ollama memsearch config set embedding.model bge-m3
```

Milvus backend를 Milvus Server로 설정합니다.

프로젝트 로컬 설정:

```bash
uv run --extra ollama memsearch config set milvus.uri http://localhost:19530 --project
```

전역 설정으로 바꾸려면:

```bash
uv run --extra ollama memsearch config set milvus.uri http://localhost:19530
```

최종 설정 확인:

```bash
uv run --extra ollama memsearch config list --resolved
```

기대값:

```toml
[milvus]
uri = "http://localhost:19530"

[embedding]
provider = "ollama"
model = "bge-m3"
```

## 4. Milvus Server에 재색인

Milvus backend나 임베딩 모델을 바꾸면 재색인이 필요합니다.

`mem/docs`를 예시로 색인:

```bash
uv run --extra ollama memsearch index docs --collection test_docs_bge_m3_server --force
```

기대 결과:

```text
Indexed 458 chunks.
```

통계 확인:

```bash
uv run --extra ollama memsearch stats --collection test_docs_bge_m3_server
```

기대 결과:

```text
Total indexed chunks: 458
```

## 5. 단일 검색 확인

```bash
uv run --extra ollama memsearch search \
  "How do I configure Ollama embeddings?" \
  --collection test_docs_bge_m3_server \
  --top-k 3 \
  --json-output
```

정상이라면 색인된 문서에서 JSON 검색 결과가 반환됩니다.

## 6. 병렬 검색 확인

CLI 검색 3개를 동시에 실행합니다.

```bash
uv run --extra ollama memsearch search "configuration" \
  --collection test_docs_bge_m3_server \
  --top-k 1 \
  --json-output > /tmp/memsearch-server-q1.json &

uv run --extra ollama memsearch search "installation" \
  --collection test_docs_bge_m3_server \
  --top-k 1 \
  --json-output > /tmp/memsearch-server-q2.json &

uv run --extra ollama memsearch search "ollama embeddings" \
  --collection test_docs_bge_m3_server \
  --top-k 1 \
  --json-output > /tmp/memsearch-server-q3.json &

wait

wc -c \
  /tmp/memsearch-server-q1.json \
  /tmp/memsearch-server-q2.json \
  /tmp/memsearch-server-q3.json
```

세 파일이 모두 0보다 크면 병렬 검색이 성공한 것입니다.

실제 확인 결과:

```text
1094 /tmp/memsearch-server-q1.json
 291 /tmp/memsearch-server-q2.json
 453 /tmp/memsearch-server-q3.json
```

이 결과는 Milvus Server backend에서 병렬 CLI 검색이 정상 동작한다는 뜻입니다.

## 운영 메모

### `uv run --extra ollama` 사용

이 repository에서는 `memsearch`가 전역 CLI로 설치되어 있지 않을 수 있습니다. 이 경우 다음 형식으로 실행합니다.

```bash
uv run --extra ollama memsearch ...
```

`--extra ollama`는 Ollama Python client가 optional dependency이기 때문에 필요합니다.

### Milvus 데이터는 git에 넣지 않기

Milvus Docker Compose runtime 데이터는 아래에 저장됩니다.

```text
infra/milvus/volumes/
```

이 디렉터리는 git ignore 대상이어야 합니다.

### 로컬 memsearch 설정은 git에 넣지 않기

프로젝트 로컬 설정 파일:

```text
mem/.memsearch.toml
```

이 파일은 로컬 머신 설정이므로 commit하지 않습니다.

### 검색 전 색인 필요

Milvus는 파생 index입니다. 원천 데이터는 markdown 파일입니다.

Milvus Server 데이터를 삭제했거나 임베딩 모델을 바꿨다면 다시 색인합니다.

```bash
uv run --extra ollama memsearch index <paths> --force
```

### Milvus Lite도 단일 프로세스에는 사용할 수 있음

Milvus Lite는 단순한 로컬 단일 프로세스 사용에는 충분할 수 있습니다.

하지만 병렬 CLI 검색을 하려면 Milvus Server를 사용해야 합니다.

## 문제 해결

### `memsearch: command not found`

전역 CLI가 설치되지 않은 상태입니다. 다음처럼 실행합니다.

```bash
uv run --extra ollama memsearch --help
```

### `ModuleNotFoundError: No module named 'ollama'`

Ollama optional dependency가 없는 환경입니다. `--extra ollama`를 붙입니다.

```bash
uv run --extra ollama memsearch ...
```

### Ollama에 접속되지 않음

확인:

```bash
curl http://localhost:11434/api/tags
```

실패하면 Ollama를 시작합니다.

```bash
ollama serve
```

### BGE-M3 모델이 없음

모델을 받습니다.

```bash
ollama pull bge-m3
```

### Milvus에 접속되지 않음

확인:

```bash
cd /Users/joseongbynn/Projects/oh-my-lmt/infra/milvus
docker compose ps
curl http://localhost:9091/healthz
```

필요하면 다시 실행합니다.

```bash
docker compose up -d
```

### 병렬 검색에서 file lock 에러 발생

아직 Milvus Lite를 사용 중일 가능성이 큽니다.

현재 Milvus URI 확인:

```bash
uv run --extra ollama memsearch config get milvus.uri
```

기대값:

```text
http://localhost:19530
```

여전히 `~/.memsearch/milvus.db`가 나오면 Milvus Server URI를 다시 설정합니다.

```bash
uv run --extra ollama memsearch config set milvus.uri http://localhost:19530 --project
```
