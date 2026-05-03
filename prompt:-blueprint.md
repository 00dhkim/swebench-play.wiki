목표:
내 로컬 머신에서 SWE-bench Verified 문제를 사람이 Codex와 함께 풀 수 있는 연습 환경을 구축하라. SWE-bench Verified 문제는 좋은 소프트웨어 문제 모음집이므로, 나는 codex와 함께 이 문제를 풀어가는 과정에서 Coding Agent 활용 능력을 기르고자 한다.

핵심 방식:
나는 로컬 repo에서 Codex로 코드를 수정한다.
수정이 끝나면 git diff patch를 추출한다.
그 patch를 SWE-bench harness에 넣어 Docker 평가 환경에서 실행한다.
평가 결과와 로그를 보고 다시 수정한다.

너는 지금부터 환경 구축 담당자다. 먼저 내 시스템 상태를 확인하고, 필요한 도구를 설치하거나 설치 명령을 제시하라. 명령어는 실제 실행 가능한 수준으로 작성하라.

전제:
- OS는 Linux/Ubuntu 계열이라고 가정하되, 실제 환경을 먼저 확인하라.
- Docker가 필요하다.
- Python venv를 사용한다.
- SWE-bench 공식 repository를 clone해서 사용한다.
- Dataset은 우선 `princeton-nlp/SWE-bench_Verified`, split은 `test`를 사용한다.
- 처음에는 문제 1개만 골라서 환경이 정상 동작하는지 검증한다.
- Codex는 로컬 repo에서 작업하고, SWE-bench harness는 patch만 받아 평가한다.
- gold patch, test_patch, 정답 PR은 보지 않도록 워크플로를 구성한다.

해야 할 일:

1. 현재 시스템 확인
- OS, Python 버전, pip, git, Docker, node/npm, codex CLI 설치 여부를 확인하라.
- 부족한 항목이 있으면 설치 명령을 제시하고 실행 가능한 순서로 정리하라.
- Docker 권한 문제가 있으면 docker group 설정까지 안내하라.

2. 작업 디렉터리 구성
다음 구조로 구성하라.

~/work/swebench-play/
  SWE-bench/
  instances/
  scripts/

3. SWE-bench 설치
- `https://github.com/SWE-bench/SWE-bench.git`를 clone한다.
- Python virtualenv를 만든다.
- `pip install -e .` 및 필요한 패키지를 설치한다.
- 설치가 되었는지 간단한 import 또는 CLI 실행으로 확인한다.

4. SWE-bench Verified 문제 목록 확인 스크립트 작성
`scripts/list_instances.py`를 만들어라.
기능:
- `princeton-nlp/SWE-bench_Verified`의 `test` split을 로드한다.
- 앞에서부터 N개 instance를 출력한다.
- 출력 항목은 index, instance_id, repo, problem_statement 첫 줄이다.
- 기본 N은 50개다.

5. 특정 instance를 로컬 풀이용 repo로 세팅하는 스크립트 작성
`scripts/setup_instance.sh`를 만들어라.
입력 환경변수:
- DATASET_NAME 기본값: `princeton-nlp/SWE-bench_Verified`
- SPLIT 기본값: `test`
- INSTANCE_ID 필수

기능:
- dataset에서 INSTANCE_ID에 해당하는 item을 찾는다.
- `issue.md`를 생성하되, problem_statement만 포함한다.
- gold patch, test_patch는 파일로 저장하지 마라.
- 해당 repo를 `~/work/swebench-play/instances/$INSTANCE_ID`에 clone한다.
- base_commit으로 checkout한다.
- repo 안에 `SWE_ISSUE.md`를 복사한다.
- 마지막에 사용자가 실행할 명령을 출력한다:
  - `cd ~/work/swebench-play/instances/$INSTANCE_ID`
  - `codex`

6. Codex 풀이용 기본 프롬프트 파일 작성
`scripts/codex_prompt.md`를 만들어라.
내용은 다음 원칙을 포함하라.

- `SWE_ISSUE.md`를 읽고 issue를 해결한다.
- 처음에는 수정하지 말고 관련 파일/함수 후보만 찾는다.
- issue 요구사항과 실패 조건을 요약한다.
- 최소 patch 계획을 제시한다.
- 사용자가 승인하기 전에는 수정하지 않는다.
- 테스트 파일은 수정하지 않는다.
- 불필요한 리팩터링을 하지 않는다.
- 수정 후 변경 파일과 이유를 요약한다.

7. patch 평가 스크립트 작성
`scripts/eval_patch.sh`를 만들어라.
입력 환경변수:
- DATASET_NAME 기본값: `princeton-nlp/SWE-bench_Verified`
- SPLIT 기본값: `test`
- INSTANCE_ID 필수

기능:
- 현재 instance repo의 `git diff`를 patch로 저장한다.
- SWE-bench prediction JSONL을 생성한다.
- JSONL 형식은 다음과 같다:
  - instance_id
  - model_name_or_path: `human-codex-practice`
  - model_patch
- `python -m swebench.harness.run_evaluation`을 실행한다.
- `--max_workers 1`
- `--cache_level env`
- `--clean False`
- run_id에는 instance_id와 timestamp를 포함한다.
- 실행 후 results.json, instance_results.jsonl, 로그 위치를 출력한다.

8. baseline 자동 실행 스크립트는 아직 만들지 마라.
이번 목적은 사람이 Codex와 함께 푸는 것이다.
단일 프롬프트로 자동으로 많이 푸는 자동화는 나중에 한다.

9. 첫 번째 smoke test
- Verified dataset에서 앞쪽 instance 5개를 보여줘라.
- 내가 INSTANCE_ID를 고르면 setup_instance.sh를 실행할 수 있게 준비하라.
- 가능하면 네가 하나를 추천하되, 쉬워 보이는지 단정하지 마라.
- 환경 구축이 완료되면 다음 사용법을 출력하라.

사용법 예시:

```bash
cd ~/work/swebench-play/SWE-bench
source .venv/bin/activate

python ../scripts/list_instances.py 20

export INSTANCE_ID="선택한_instance_id"
../scripts/setup_instance.sh

cd ~/work/swebench-play/instances/$INSTANCE_ID
codex
# codex 안에서 ../scripts/codex_prompt.md 내용을 붙여넣고 작업

cd ~/work/swebench-play/SWE-bench
../scripts/eval_patch.sh
````

10. 주의사항

* gold patch, test_patch, 정답 PR을 보지 않도록 해라.
* 테스트 파일을 수정하지 않도록 해라.
* SWE-bench harness 결과가 최종 판정이다.
* 로컬 테스트 결과와 harness 결과가 다를 수 있음을 명시하라.
* 실패하면 평가 로그를 요약해서 다시 Codex에 넣을 수 있게 로그 위치를 알려줘라.

진행 방식:

* 먼저 전체 계획을 짧게 제시하라.
* 그 다음 실제 명령어와 파일 생성을 순서대로 수행하라.
* 각 단계가 끝나면 성공 여부를 확인하라.
* 중간에 오류가 나면 오류 메시지를 읽고 원인을 분석한 뒤, 수정 명령을 제시하라.
* 내가 복사해서 재사용할 수 있도록 최종적으로 생성된 스크립트 목록과 사용법을 정리하라.
