# 풀 문제 목록 (problems)

`notes/gap.md`의 「올리기를 막는 것」12줄과 「기능을 깨뜨릴 수 있는 것」9줄을 모두 푼다. 전부 판을 올리면 생기는 문제이고, 하나라도 남으면 목표 판에서 앱이 뜨지 않거나 `keep.md`의 기능이 달라진다.
번호는 gap.md와 같다(막는 것 = B1~B12, 기능 = K1~K9). 문제 하나에 넷을 적는다: 문제 · 근거 · 완료 상태 · 확인 방법.
명령은 저장소 루트의 PowerShell에서 실행한다. `git grep`의 "비어 있다"는 출력이 없는 것을 말한다.

## P0. 먼저 할 일: 올리기 전 기준선
아무것도 고치기 전에 옛 판(Python 3.10, Wagtail 2.16)에서 화면과 API 응답과 DB를 `notes\baseline`에 저장한다. K1~K9 중 "같다"를 확인하는 항목은 이것이 있어야 판단할 수 있다.
- 완료 상태: `notes\baseline`에 `bakerydemodb.bak`와 홈·빵·매장·블로그·태그·검색·API 3종 응답 파일이 있고, 옛 판의 페이지 수와 이미지 수를 적어 둔 기록이 있다.
- 확인 방법: `Get-ChildItem notes\baseline`로 파일을 열어 본다. 서버를 8040으로 띄우고 저장한 뒤 끈다.

---

## 올리기를 막는 것

### B1. Python 3.12가 없다
- 문제: Django 6은 Python 3.12 이상이 필요한데 이 PC의 venv는 3.10이고 설치된 것은 3.15뿐이라 목표 판을 설치할 수 없다.
- 근거: gap.md 1-1. `runtime.txt:1`(3.10.2), `Dockerfile:1`(3.9), `Dockerfile:33`(`python3.9 -m venv`)
- 완료 상태: `.venv`의 Python이 3.12.x이고, `runtime.txt`와 Dockerfile이 3.12를 가리킨다.
- 확인 방법: `.\.venv\Scripts\python.exe --version` → `3.12.x`. `git grep -n -E "3\.9|3\.10" runtime.txt Dockerfile` → 비어 있다.

### B2. 의존성 상한이 옛 버전에 묶여 있다
- 문제: Django<4.1, wagtail<2.17 같은 상한 때문에 목표 판이 설치되지 않는다. 배포용 패키지(whitenoise, boto3, storages, psycopg2, dj-database-url)도 옛 판이다.
- 근거: gap.md 1-2. `requirements/base.txt:1-5`, `requirements/production.txt:5-10`
- 완료 상태: `pip list`에 Django 6.x와 wagtail 8.1.x가 있고 `pip check`가 깨끗하다.
- 확인 방법: `pip install -r requirements.txt` → 에러 없음. `pip list` → Django 6.x, wagtail 8.1.x. `pip check` → "No broken requirements found".

### B3. `wagtail.core` 임포트가 남아 있다
- 문제: `wagtail.core`는 Wagtail 5.0에서 제거되어 앱이 임포트 단계에서 죽는다.
- 근거: gap.md 1-3. `base/blocks.py:3`, `base/models.py:16-17`, `blog/models.py:14-15`, `breads/models.py:10-11`, `base/templatetags/navigation_tags.py:3`, `base/management/commands/load_initial_data.py:8`, `urls.py:12`
- 완료 상태: 코드에 `wagtail.core`가 하나도 없고 `wagtail`의 새 경로를 쓴다.
- 확인 방법: `git grep -n "wagtail\.core" -- bakerydemo` → 비어 있다. `manage.py check` → 이슈 0건.

### B4. 옛 마이그레이션이 `wagtail.core`를 참조한다
- 문제: 마이그레이션 파일이 `wagtail.core.fields`·`wagtail.core.blocks`를 불러서 `migrate`가 임포트 단계에서 실패한다.
- 근거: gap.md 1-4. `base/migrations/0001_initial.py:8-9`, `0002_…:6-7`, `blog/migrations/0001_initial.py:10-11`, `0003_…:6-7`, `breads/migrations/0001_initial.py:8-9`, `0003_…:6-7`
- 완료 상태: 새 DB에서 `migrate`가 끝까지 돌고, 모델과 마이그레이션이 어긋나지 않는다.
- 확인 방법: B3의 `git grep`이 `migrations/`에서도 비어 있다. 빈 DB로 `manage.py migrate` → 에러 없음. `manage.py makemigrations --check --dry-run` → "No changes detected".

### B5. 제거된 패널 클래스를 쓴다
- 문제: `wagtail.admin.edit_handlers`, `ImageChooserPanel`, `StreamFieldPanel`, `SnippetChooserPanel`이 제거되어 모델이 로드되지 않는다.
- 근거: gap.md 1-5. `base/models.py:8-19,60,130,253,265,321,356-357`, `blog/models.py:13,16,18,82-83,156`, `breads/models.py:7-8,14,127-128`
- 완료 상태: 패널을 `wagtail.admin.panels`의 `FieldPanel` 계열로 쓰고, 관리자 편집 화면이 열린다.
- 확인 방법: `git grep -n -E "edit_handlers|ImageChooserPanel|StreamFieldPanel|SnippetChooserPanel" -- bakerydemo` → 비어 있다. `/admin/`에서 블로그 글 편집 화면을 열어 이미지 선택 단추가 동작하는지 본다.

### B6. modeladmin이 제거되어 관리자 메뉴가 사라진다
- 문제: 빵 종류·국가·재료·직원·푸터 문구를 관리하는 메뉴가 `wagtail.contrib.modeladmin`에 의존한다.
- 근거: gap.md 1-6. `base/wagtail_hooks.py:1-2,24-72`, `settings/base.py:57`
- 완료 상태: 같은 다섯 항목을 관리자에서 같은 이름의 메뉴로 열고 편집할 수 있다.
- 확인 방법: `git grep -n modeladmin -- bakerydemo` → 비어 있다. `/admin/` 사이드바에서 각 메뉴를 열어 올리기 전과 같은 항목 수가 나오는지 본다.

### B7. wagtailfontawesome가 Wagtail 8과 맞지 않을 수 있다
- 문제: 1.1.3판이 Wagtail 8과 호환되지 않거나, 지원 끝난 `pkg_resources`에 의존해 경고나 오류를 낸다. 확인되지 않은 추정이다.
- 근거: gap.md 1-7. `settings/base.py:65`, `templates/includes/head.html:30`, `requirements/base.txt:4`
- 완료 상태: 호환되는 판으로 올렸거나 대체했고, 시작할 때 `pkg_resources` 경고가 없다.
- 확인 방법: `manage.py check`와 `runserver` 로그에 `pkg_resources` 경고가 없다. 홈 화면이 열리고 관리자 아이콘이 보인다. 패키지를 뺐다면 `git grep -n fontawesome -- bakerydemo` → 비어 있다.

### B8. debug-toolbar가 프로덕션에도 노출된다
- 문제: 설치 앱, 미들웨어, URL에 무조건 들어가 있어 운영에서도 노출되고, 4 미만 상한이 Django 6과 맞지 않는다.
- 근거: gap.md 1-8. `settings/base.py:66,78`, `urls.py:5,24`, `requirements/base.txt:5`
- 완료 상태: 개발 설정에서만 켜지고, 프로덕션 설정에서는 `/__debug__/`가 열리지 않는다.
- 확인 방법: `DEBUG`를 끈 서버에서 `curl.exe -s -o NUL -w "%{http_code}" http://localhost:8040/__debug__/` → 404. `git grep -n debug_toolbar -- bakerydemo` → 개발용 설정에만 나온다.

### B9. 제거된 스토리지 설정을 쓴다
- 문제: `STATICFILES_STORAGE`와 `DEFAULT_FILE_STORAGE`가 Django 5.1에서 제거되어 프로덕션의 정적 파일과 미디어 저장이 설정되지 않는다.
- 근거: gap.md 1-9. `settings/production.py:92,101,110`
- 완료 상태: `STORAGES` 설정으로 옮겨져 있고 `collectstatic`이 성공한다.
- 확인 방법: `git grep -n -E "STATICFILES_STORAGE|DEFAULT_FILE_STORAGE" -- bakerydemo` → 비어 있다. `$env:DJANGO_SETTINGS_MODULE='bakerydemo.settings.production'; .\.venv\Scripts\python.exe manage.py collectstatic --noinput` → 성공.

### B10. elasticsearch5 백엔드가 없다
- 문제: 현재 Wagtail에 없는 백엔드와 `elasticsearch==5.5.3`을 가리켜서, ES를 쓰는 프로덕션에서 검색이 시작되지 않는다.
- 근거: gap.md 1-10. `settings/production.py:54`, `requirements/production.txt:2`, `search/views.py:19`
- 완료 상태: 현재 지원되는 ES 백엔드로 바꾸었거나 DB 검색만 쓰기로 정리했고, `search/views.py`의 분기가 그에 맞다.
- 확인 방법: `git grep -n -i elasticsearch5 -- bakerydemo requirements` → 비어 있다. `ELASTICSEARCH_ENDPOINT`를 지정해 production 설정으로 `manage.py check` → 에러 없음. 실제 ES 서버가 없으면 검색 동작 자체는 확인하지 못한다.

### B11. Dockerfile이 새 이미지에서 빌드되지 않는다
- 문제: `mime-support`, `libpcre3`, `libjpeg62-turbo`가 새 Debian에서 없어졌거나 이름이 바뀌었다.
- 근거: gap.md 1-11. `Dockerfile:9,10,12,27,28`
- 완료 상태: python:3.12 기반 이미지가 빌드되고 안에서 앱이 뜬다.
- 확인 방법: `docker build -t bakerydemo .` → 성공. `docker run --rm bakerydemo python --version` → `3.12.x`.

### B12. StreamField가 JSON으로 변환되지 않는다
- 문제: StreamField JSON 변환 마이그레이션이 한 번도 없었고 Wagtail 6.0부터 JSON이 기본이라서, 2.16에서 8.1로 한 번에 올리면 기존 본문이 변환되지 않거나 마이그레이션이 실패할 수 있다. 중간 단계가 필요한지는 확인되지 않은 추정이다.
- 근거: gap.md 1-12. `base/models.py:124,174,306,350`, `blog/models.py:70`, `breads/models.py:101`(`use_json_field` 없음)
- 완료 상태: 백업 DB를 올려도 `migrate`가 성공하고, 모든 페이지 본문이 올리기 전과 같다.
- 확인 방법: `notes\baseline\bakerydemodb.bak` 복사본으로 `migrate` → 에러 없음. 블로그·빵·매장·홈·갤러리 화면이 `notes\baseline` 저장본과 같다. `/admin/`에서 본문 블록이 열린다.

---

## 기능이 깨질 수 있는 것

### K1. 좁은 화면의 ☰ 메뉴 (keep A)
- 문제: ☰ 단추가 Bootstrap 3의 `data-toggle`과 jQuery 1.12.4에 의존해서, 프런트 자산을 바꾸면 메뉴가 열리지 않는다.
- 근거: gap.md 2-A. `templates/includes/header.html:9`, `templates/base.html:42-43`, `templates/includes/head.html:27`
- 완료 상태: 좁은 화면에서 ☰로 메뉴가 열리고 닫히며, 홈과 위 메뉴의 모든 항목으로 간다.
- 확인 방법: 창 너비를 약 800px 이하로 줄여 ☰를 누른다. 개발자 도구에서 `aria-expanded`가 `true`/`false`로 바뀌는지 본다. 메뉴 항목을 하나씩 눌러 본다.

### K2. 블로그 태그 화면의 순서 (keep B)
- 문제: 태그 화면(`get_posts`)에는 정렬 지정이 없어 순서가 DB 기본값에 맡겨져 있다. 올린 뒤 순서가 달라질 수 있다.
- 근거: gap.md 2-B. `blog/models.py:206-211`(목록 정렬은 `:173-174`)
- 완료 상태: 목록은 최신순이고, 태그 화면의 순서가 `notes\baseline` 저장본과 같다.
- 확인 방법: `/blog/`와 `/blog/tags/<slug>/`의 글 제목 순서를 baseline 저장본과 비교한다.

### K3. 블로그 태그 뷰의 렌더링 (keep B)
- 문제: 태그 뷰가 페이지 컨텍스트 없이 `render`를 호출해서, 최신 Wagtail에서 템플릿이 `page`를 요구하면 깨질 수 있다.
- 근거: gap.md 2-B. `blog/models.py:181-198`
- 완료 상태: 태그 화면이 200으로 열리고 제목과 안내 문구가 나온다. 없는 태그는 안내 메시지와 함께 목록으로 돌아간다.
- 확인 방법: `/blog/tags/<slug>/` → "Viewing all blog posts by …"가 나온다. `/blog/tags/없는태그/` → 목록으로 돌아가고 메시지가 뜬다.

### K4. 매장 영업 상태 (keep D)
- 문제: 영업 여부가 서버의 현재 시각(시간대 없음)으로 계산되어 시각에 따라 결과가 달라지고, 올린 뒤 시간대 처리가 달라질 수 있다.
- 근거: gap.md 2-D. `locations/models.py:185-199`
- 완료 상태: 매장 상세에 요일별 영업시간이 나오고, 영업 중과 영업 종료 문구가 시각에 맞게 바뀐다.
- 확인 방법: 매장 상세를 열어 표와 문구를 본다. 영업시간을 지금 시각 전후로 바꿔 두 문구가 모두 나오는지 확인한다.

### K5. 검색 기록과 결과 개수 (keep E)
- 문제: `Query.get`·`add_hit`과 `search_promotions`가 현재 판에 그대로 있는지 확인되지 않았고, DB 검색 백엔드는 순위가 바뀔 수 있다.
- 근거: gap.md 2-E. `search/views.py:6,38-41`, `settings/base.py:44,181`
- 완료 상태: 검색하면 맞는 글·빵·매장이 나오고, 결과 없음과 빈 검색 문구도 같다.
- 확인 방법: `/search/?q=bread`가 글·빵·매장을 섞어 보여 준다. 결과 개수를 `notes\baseline\search__q_bread.txt`와 비교한다. 없는 검색어와 빈 검색의 문구를 본다.

### K6. 검색 결과 순서 (keep E)
- 문제: 모델별로 검색한 뒤 id로 합치는 구조라 결과 순서가 정해져 있지 않다. 올린 뒤 순서가 달라질 수 있다.
- 근거: gap.md 2-E. `search/views.py:19-33`
- 완료 상태: 같은 검색어의 결과 순서가 baseline과 같다. 달라진다면 달라진 것을 알고 받아들인 기록이 있다.
- 확인 방법: 같은 검색어의 결과 제목 순서를 baseline과 비교한다.

### K7. 문의 제출과 감사 화면 (keep F)
- 문제: `AbstractEmailForm`·`FormField` 계열이 바뀌었을 수 있어 제출이 깨질 수 있다.
- 근거: gap.md 2-F. `base/models.py:330-346`, `templates/base/form_page_landing.html`
- 완료 상태: 문의를 보내면 감사 화면이 뜨고, 필수 항목을 비우면 오류가 나온다.
- 확인 방법: 문의 페이지에서 항목을 채워 보내 감사 화면을 확인한다. 항목을 비워 보내 오류를 확인한다. 서버 콘솔에 메일이 출력되는지 본다(`EMAIL_BACKEND`가 console).

### K8. API 응답의 항목 이름과 값 (keep H)
- 문제: `api_fields`가 없어 Wagtail 기본 필드가 나가는데, 버전이 바뀌면 `meta` 구성이 달라질 수 있다. 8.1은 `django-ninja`도 새로 요구한다.
- 근거: gap.md 2-H. `api.py:12-14`, `urls.py:19`
- 완료 상태: `/api/v2/pages/`·`images/`·`documents/` 응답의 항목 이름과 값이 baseline과 같다. 달라진 필드가 있으면 필드 이름을 지정해서 맞춘다.
- 확인 방법: 올린 뒤 `curl.exe -s http://localhost:8040/api/v2/pages/ -o after.json`을 받아 `Compare-Object (Get-Content notes\baseline\api_v2_pages_.txt) (Get-Content after.json)` → 차이 없음. images와 documents도 같다.

### K9. DB의 페이지와 이미지 (keep I)
- 문제: 옛 DB의 마이그레이션 이력이 새 판과 충돌할 수 있다. B3·B4·B12와 얽혀 있다.
- 근거: gap.md 2-I. `settings/base.py:116-121`(DB는 `.gitignore:15`로 추적 제외)
- 완료 상태: 올린 뒤 페이지 수와 이미지 수가 올리기 전과 같고, 페이지 URL과 이미지 파일이 열린다.
- 확인 방법: 백업 복사본으로 올린 뒤 `manage.py shell`에서 `from wagtail.models import Page; from wagtail.images.models import Image; print(Page.objects.count(), Image.objects.count())`를 실행해 P0에서 적어 둔 숫자와 비교한다. 이미지 URL을 몇 개 열어 본다.

---

## 순서에 대한 메모
- 다른 문제의 전제가 되는 것: B1 → B2 → B3·B4·B5·B6 → B12 순으로 풀어야 앱이 뜨고, 그 뒤에 K1~K9를 확인할 수 있다.
- B7과 B12는 아직 문서나 실행으로 확인하지 않은 추정이라, 풀기 전에 먼저 확인한다.
