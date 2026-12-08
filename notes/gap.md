# 올리기 전 문제 목록 (gap)

Wagtail 2.16 · Django 4.0 · Python 3.9/3.10 → Wagtail 8.1 · Django 6 · Python 3.12.
아직 아무것도 고치지 않은 상태에서 코드와 PyPI 정보를 읽고 정리했다. 경로는 저장소 루트 기준.

- 목표 버전은 PyPI에 실제로 있다: wagtail 8.1.1(Python >=3.11, Django >=5.2), Django 6.1.4(Python >=3.12).
- 확인 방법 열: **코드** = 파일을 직접 읽어 확인, **지식** = Wagtail·Django 릴리스 변경 기록에 기댄 것으로 올리기 전에 문서나 실행으로 확인해야 한다.

## 1. 올리기를 막는 것

| # | 막는 것 | 근거(파일:줄) | 확인 방법 |
|---|---|---|---|
| 1 | 이 PC에 Python 3.12가 없다. venv는 3.10.22, 설치된 것은 3.15뿐이다. Django 6은 3.12 이상이 필요하다. | 실행 결과, `runtime.txt:1`(3.10.2), `Dockerfile:1`(3.9), `Dockerfile:33`(`python3.9 -m venv`) | 코드 |
| 2 | 의존성 상한이 옛 버전에 고정돼 설치가 불가능하다. | `requirements/base.txt:1-5`(Django<4.1, wagtail<2.17, wagtailfontawesome<1.2, debug-toolbar<4), `requirements/production.txt:5-10`(whitenoise<5.1, boto3 1.9, storages<1.9, psycopg2<3, dj-database-url 0.4) | 코드 |
| 3 | `wagtail.core`는 Wagtail 5.0에서 제거되었다. 임포트를 `wagtail`로 바꿔야 한다. | `bakerydemo/base/blocks.py:3`, `base/models.py:16-17`, `blog/models.py:14-15`, `breads/models.py:10-11`, `base/templatetags/navigation_tags.py:3`, `base/management/commands/load_initial_data.py:8`, `urls.py:12` | 코드와 지식 |
| 4 | 옛 마이그레이션 파일이 `wagtail.core.fields`·`wagtail.core.blocks`를 참조한다. 이대로는 `migrate`가 임포트 단계에서 죽는다. | `base/migrations/0001_initial.py:8-9`, `0002_…:6-7`, `blog/migrations/0001_initial.py:10-11`, `blog/migrations/0003_…:6-7`, `breads/migrations/0001_initial.py:8-9`, `breads/migrations/0003_…:6-7` | 코드와 지식 |
| 5 | `wagtail.admin.edit_handlers`와 `ImageChooserPanel`·`StreamFieldPanel`·`SnippetChooserPanel`은 5.0 이후 제거되었다. `wagtail.admin.panels`로 옮기고 `FieldPanel`로 통일해야 한다. | `base/models.py:8-19` 및 패널 사용처 `:60,130,253,265,321,356-357`, `blog/models.py:13,16,18,82-83,156`, `breads/models.py:7-8,14,127-128` | 코드와 지식 |
| 6 | `wagtail.contrib.modeladmin`은 Wagtail 6.0에서 제거되었다. 관리자의 빵 종류·국가·재료·직원·푸터 메뉴가 사라지므로 스니펫 viewset으로 옮겨야 한다. | `base/wagtail_hooks.py:1-2,24-72`, `settings/base.py:57` | 코드와 지식 |
| 7 | `wagtailfontawesome 1.1.3`은 Wagtail 8과 호환되지 않을 가능성이 크다. `pkg_resources`(setuptools)에도 의존해 경고를 낸다. | `settings/base.py:65`, `templates/includes/head.html:30`, `requirements/base.txt:4` | 지식(설치로 확인 필요) |
| 8 | `django-debug-toolbar`가 설치 앱·미들웨어·URL에 무조건 들어가 있다. 4 미만 상한이 Django 6과 맞지 않는다. | `settings/base.py:66,78`, `urls.py:5,24`, `requirements/base.txt:5` | 코드 |
| 9 | Django 5.1에서 `STATICFILES_STORAGE`·`DEFAULT_FILE_STORAGE` 설정이 제거되었다. 프로덕션 정적 파일과 미디어 저장이 설정되지 않는다(`STORAGES`로 이전 필요). | `settings/production.py:92,101,110` | 코드와 지식 |
| 10 | `elasticsearch5` 백엔드는 현재 Wagtail에 없고 `elasticsearch==5.5.3`도 설치되지 않는다. 프로덕션에서 ES를 쓰면 검색이 시작되지 않는다. | `settings/production.py:54`, `requirements/production.txt:2`, `search/views.py:19` | 코드와 지식 |
| 11 | Dockerfile이 새 Debian 이미지에서 빌드되지 않는다. `mime-support`·`libpcre3`·`libjpeg62-turbo`가 없어졌거나 이름이 바뀌었다. | `Dockerfile:9,10,12,27,28` | 코드와 지식 |
| 12 | StreamField를 JSON 방식으로 바꾸는 마이그레이션이 한 번도 없었다. Wagtail 6.0부터 JSON이 기본이어서 2.16에서 8.1로 한 번에 올리면 기존 본문이 변환되지 않거나 마이그레이션이 실패할 수 있다. 중간 단계(5.2 부근)를 거치는지 먼저 확인해야 한다. | `base/models.py:124,174,306,350`, `blog/models.py:70`, `breads/models.py:101`에 `use_json_field` 없음 | 코드와 지식(가장 불확실) |

## 2. 올리면 깨질 수 있는 기능

keep.md 항목 기준. 이미 막힌 것은 위 표의 번호로 가리킨다.

| 기능 | 위험 | 근거(파일:줄) | 확인 방법 |
|---|---|---|---|
| A. 메뉴 | ☰ 단추는 Bootstrap 3의 `data-toggle` 속성과 jQuery 1.12.4에 의존한다. 프런트를 교체하면 메뉴가 안 열린다. 올리기만 하면 영향은 없다. | `templates/includes/header.html:9`, `templates/base.html:42-43`, `templates/includes/head.html:27` | 코드 |
| B. 블로그 | 태그 화면에는 정렬 지정이 없어 순서가 DB 기본값에 맡겨져 있다. 올린 뒤 순서가 달라질 수 있다. | `blog/models.py:206-211`(`get_posts`), 반면 목록은 `:173-174`에서 정렬 | 코드 |
| B. 블로그 | `RoutablePageMixin`의 태그 뷰가 페이지 컨텍스트 없이 `render`를 호출한다. 최신 Wagtail에서 템플릿이 `page`를 요구하면 깨질 수 있다. | `blog/models.py:181-198` | 코드와 지식 |
| D. 매장 | 영업 여부가 `datetime.now()`(시간대 없음)로 계산된다. 서버 시각에 따라 결과가 달라져 비교가 어렵다. | `locations/models.py:185-199` | 코드 |
| E. 검색 | `Query.get`·`add_hit`, `wagtail.contrib.search_promotions`가 현재 판에 그대로 있는지 확인이 필요하다. DB 검색 백엔드는 순위가 바뀔 수 있다. | `search/views.py:6,38-41`, `settings/base.py:44,181` | 코드와 지식 |
| E. 검색 | 3개 모델을 따로 검색한 뒤 id로 다시 묶는 구조라 결과 순서가 정해져 있지 않다. 올린 뒤 순서가 달라질 수 있다. | `search/views.py:19-33` | 코드 |
| F. 문의 | `AbstractEmailForm`·`FormField` 계열이 바뀌었을 수 있다. 감사 화면이 뜨는지 실제 제출로 확인해야 한다. | `base/models.py:330-346`, `templates/base/form_page_landing.html` | 코드와 지식 |
| H. API | `api_fields`가 없어 Wagtail 기본 필드가 그대로 나간다. 버전이 바뀌면 `meta` 구성이 달라질 수 있다. 8.1은 `django-ninja`도 새로 요구한다. | `api.py:12-14`, `urls.py:19` | 코드와 지식 |
| I. 데이터 | 기존 SQLite DB(`bakerydemodb`, 1.2MB)에 2.16 시점의 마이그레이션 이력이 쌓여 있다. 위 3·4·12번이 얽혀 있어 올리기 전에 DB를 복사해 두어야 한다. | `settings/base.py:116-121`. DB는 git 추적 제외(`.gitignore:15`) | 코드 |
| 관리자 | 위 6번 때문에 사라지는 메뉴 외에, 홈 화면 패널(중첩된 `MultiFieldPanel`)도 새 `panels` API로 다시 써야 한다. | `base/models.py:252-282` | 코드와 지식 |
| 설정 | `USE_L10N`은 Django 5.0에서 제거되어 남겨 두어도 효과가 없다. 낮은 위험. | `settings/base.py:152` | 코드와 지식 |

## 첫 판단
- 가장 먼저 풀 것: 1번(Python 3.12 설치)과 12번(StreamField JSON 변환 경로). 12번 때문에 "한 번에 올린다"가 가능한지부터 정해야 한다.
- 3~6번은 기계적인 수정이지만 양이 많아, 테스트로 먼저 기능을 고정하는 4부 순서가 맞다.
- 가장 불확실한 항목은 12번과 7번. 문서를 읽거나 임시 환경에 설치해 보면 바로 확인할 수 있다.
