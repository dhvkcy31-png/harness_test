# bakerydemo 업그레이드

## 목표
- 올릴 곳: Wagtail 8.1 · Django 6 · Python 3.12. 지금은 Wagtail 2.16 · Django 4.0 · Python 3.9/3.10이다.
- 그대로 둘 것: `notes/keep.md`의 유지 기능 전부(메뉴, 블로그, 빵, 매장, 검색, 문의, `/api/v2/` 응답, DB의 페이지와 이미지).
- 하지 않을 것: 기능 추가, 리팩터링, 디자인 변경, 이름 바꾸기. 업그레이드에 필요한 변경만 한다.
- 기준 문서: `notes/request.md`(요청), `notes/keep.md`(유지 기능), `notes/gap.md`(차이), `notes/problems.md`(풀 문제 B1~B12, K1~K9).
- 끝의 정의: `notes/problems.md`의 문제마다 "확인 방법"을 직접 실행해 "완료 상태"가 되었음을 보인 것.

## 실행 명령
저장소 루트의 PowerShell 기준이다.
- 앱 Python: `.\.venv\Scripts\python.exe` (Python 3.12로 새로 만들 환경. 전역 Python에는 패키지를 설치하지 않는다.)
- 설치: `.\.venv\Scripts\python.exe -m pip install -r requirements.txt`
- 점검: `.\.venv\Scripts\python.exe manage.py check`, `.\.venv\Scripts\python.exe manage.py makemigrations --check --dry-run`
- 서버: `.\.venv\Scripts\python.exe manage.py runserver 8040` (확인이 끝나면 끈다.)
- 테스트: `.\.venv\Scripts\python.exe manage.py test` (테스트는 아직 없다. 4부에서 만든다.)
- 초기 데이터: `.\.venv\Scripts\python.exe manage.py load_initial_data`

## 폴더 규칙
| 폴더·파일 | Claude가 해도 되는 일 |
|---|---|
| `bakerydemo/` 앱 코드(`base`, `blog`, `breads`, `locations`, `search`, `urls.py`, `api.py`) | 업그레이드에 필요한 수정만 한다. 임포트 경로, 제거된 API 교체 등. |
| `bakerydemo/*/migrations/` | 임포트 경로(`wagtail.core` → `wagtail`)만 고친다. 필드 정의, 순서, 이름은 바꾸지 않는다. 새 마이그레이션은 사용자에게 먼저 묻는다. |
| `bakerydemo/settings/` | 제거된 설정과 백엔드를 바꾼다. `SECRET_KEY` 등 비밀 값은 출력하거나 새로 만들지 않는다. |
| `bakerydemo/templates/`, `bakerydemo/static/` | 목표 판에서 깨지는 부분만 고친다. 화면 디자인은 바꾸지 않는다. |
| `requirements/`, `requirements.txt`, `runtime.txt`, `Dockerfile`, `Procfile` | 버전과 패키지를 바꾼다. 버전은 PyPI에서 확인한 값만 쓴다. |
| `notes/` | 새 파일을 만들고 쓸 수 있다. 기존 문서의 내용을 바꾸려면 이유를 보고한다. `notes/baseline/`은 읽기만 하고 덮어쓰지 않는다. |
| `bakerydemodb`, `bakerydemo/media/` | DB를 바꾸는 명령(`migrate` 등) 전에 복사본을 만들고, 원본에는 직접 실행하지 않는다. git이 추적하지 않아 복구할 수 없다. |
| `.venv/`, `.git/`, `.env` | 건드리지 않는다. `.venv`는 사용자가 허락할 때만 새로 만든다. |
| 테스트 폴더(만든 뒤) | 새 테스트는 만들 수 있다. 만든 테스트의 기대값과 기존 테스트는 고치지 않는다. |

## 공통 규칙
- **목표 판으로 한 번에 올린다.** 중간 판에 멈춰서 올리지 않는다. 단, 한 번에 올려서는 풀 수 없는 문제(예: StreamField JSON 변환, B12)를 만나면 멈추고 보고한다.
- **테스트와 기대값은 고치지 않는다.** 테스트가 실패하면 앱을 고친다. 테스트를 지우거나 느슨하게 바꾸거나 기대값을 새 결과에 맞추지 않는다. 기대값이 틀렸다고 판단되면 보고하고 사용자가 결정한다.
- **커밋은 내가 한다.** `git commit`, `git push`, 브랜치 병합, 되돌리기는 하지 않는다. 파일을 바꾼 뒤에는 `git status`로 무엇이 바뀌었는지만 보고한다. `.env`, 비밀키, DB 파일은 커밋 대상이 아니다.
- **직접 실행해서 확인한다.** 끝났다고 말하기 전에 `notes/problems.md`의 확인 방법을 실행하고 출력을 근거로 든다. 실행하지 않은 것은 "확인하지 않음", 릴리스 노트 기억에 기댄 것은 "추정"이라고 쓴다. 실패는 출력 그대로 보고한다.
- **범위를 지킨다.** `problems.md`에 없는 문제를 발견하면 고치지 말고 보고한다. 사용자가 "고치지 마"라고 한 단계에서는 읽기만 한다.
- **기준선을 먼저 저장한다.** 고치기 전에 `notes/baseline/`이 있어야 한다. 없으면 만들자고 먼저 말한다.

## 보고 틀
답은 한국어로, 아래 세 부분으로 쓴다. 문제는 번호(B3, K8 등)로, 코드는 `파일:줄`로 가리킨다.
1. **결론**: 무엇을 했고 지금 어떤 상태인지 한두 문장.
2. **근거**: 실행한 명령과 그 출력, 바꾼 파일. 확인하지 않은 것과 추정한 것은 구분해서 적는다.
3. **판단할 것**: 사용자가 정해야 하는 것과 선택지. 없으면 "없음".
