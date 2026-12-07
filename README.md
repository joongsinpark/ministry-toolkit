# ministry-toolkit · 교회 사역 오픈소스 툴킷

**하루에 하나씩, 교회 사역을 가볍게 만드는 웹 도구.**  
Small, install-free web tools for church ministry & pastors — one tool a day.

- 🌐 바로 쓰기: **https://joongsinpark.github.io/ministry-toolkit/**
- 🧩 설치도, 회원가입도 없습니다. 브라우저에서 열면 끝입니다.
- 🔒 입력한 값은 서버로 보내지 않습니다. 모든 계산은 브라우저 안에서만 이루어집니다.
- 📄 [MIT License](LICENSE) — 자유롭게 쓰고, 고치고, 나눠 주세요.

---

## 도구 목록

| Day | 도구 | 설명 | 링크 |
| --- | --- | --- | --- |
| 01 | **예배 순서 타임테이블** | 각 순서의 소요 시간을 넣으면 시작 시각 기준 예상 시각과 전체 종료 시각을 계산하고, 표를 복사해 팀과 공유 | [열기](docs/tools/01-worship-timer/index.html) |
| 02 | **성경·찬양 슬라이드 분할기** | 가사·성경 본문을 16:9 예배 화면에 맞춰 슬라이드로 나누고, 배경 테마와 글자 크기를 골라 복사·TXT로 내보내기 | [열기](https://joongsinpark.github.io/ministry-toolkit/tools/02-slide-splitter/) |

> 목록은 매일 하나씩 늘어납니다. 새 도구는 `docs/tools/NN-tool-name/`에 추가되고 위 표와 [포털 페이지](docs/index.html)에 함께 등록됩니다.

### Day 01 · 예배 순서 타임테이블 (Worship Order Timetable)

예배·행사 순서를 미리 정리해 두고 싶을 때 쓰는 계산기입니다.

- 순서 이름과 소요 시간(분)만 입력 → 각 순서의 **시작·종료 예상 시각**과 **전체 종료 시각** 자동 계산
- 시작 시각 변경 시 전체 표가 즉시 다시 계산
- **표를 텍스트로 복사**해 카카오톡·문자·메신저로 팀에 공유
- 브라우저에 자동 저장되어, 창을 닫아도 다음에 그대로 이어서 사용
- 휴대폰·인쇄 모두 대응

### Day 02 · 성경·찬양 슬라이드 분할기 (Bible & Hymn Slide Splitter)

주보에 실을 가사와 본문을 예배 화면용 슬라이드로 미리 나눠 두고 싶을 때 쓰는 도구입니다.

- **찬양 가사 모드** — 빈 줄로 나눈 절·후렴 경계를 먼저 지키고, 화면당 줄 수(1~4줄)에 맞춰 자동 분할
- **성경 본문 모드** — `1`, `1.`, `1절`, `창 1:1` 같은 절 번호를 인식해 절마다 새 화면으로 나누고, 긴 절은 문장·절 경계에서 다음 화면으로 이어서 표시
- **16:9 실시간 미리보기** — 어두운 네이비·블랙·화이트 배경, 글자 크기 조절, 한 장씩 넘기기와 전체 그리드 보기
- **복사·내보내기** — 구분자(빈 줄 / `---`)를 골라 전체 복사, 슬라이드 한 장만 클릭 복사, `.txt` 다운로드
- 입력값·설정 자동 저장, 한국어 / 영어 UI 전환

## 저장소 구조

```
ministry-toolkit/
├── .github/
│   └── ISSUE_TEMPLATE/tool-request.md   # 도구 아이디어 제안 템플릿
├── docs/                                # GitHub Pages로 배포되는 정적 사이트 (main → /docs)
│   ├── .nojekyll                        # Jekyll 처리 없이 정적 파일 그대로 배포
│   ├── index.html                       # 도구 포털 (한국어/English)
│   ├── assets/style.css
│   └── tools/
│       ├── 01-worship-timer/index.html  # Day 1 도구
│       └── 02-slide-splitter/index.html # Day 2 도구
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

배포는 GitHub Pages의 **Deploy from a branch** 방식입니다. 저장소 **Settings → Pages → Build and deployment**에서 Source를 `Deploy from a branch`, 브랜치를 `main`, 폴더를 `/docs`로 지정하면, `main`에 푸시할 때마다 `docs/` 폴더가 그대로 사이트로 배포됩니다.

## 로컬에서 실행하기

빌드 과정이 없습니다. `docs/index.html`을 브라우저로 열면 바로 동작합니다.

조금 더 실제 환경과 같게 확인하려면 저장소 루트에서:

```bash
python3 -m http.server 8000 --directory docs
# 브라우저에서 http://localhost:8000 접속
```

## 새 도구 추가하기

1. `docs/tools/NN-tool-name/index.html` 파일을 만듭니다 (순수 HTML/CSS/JS).
2. `docs/index.html`의 도구 목록에 카드를 추가합니다.
3. 이 README의 도구 목록 표에 한 줄 추가합니다.
4. `main`에 푸시하면 GitHub Pages(`main` → `/docs`)로 자동 배포됩니다.

자세한 규칙은 [CONTRIBUTING.md](CONTRIBUTING.md)를 봐 주세요.

## 기여하기 (Contributing)

- 💡 **필요한 도구 제안**: [도구 제안 이슈](issues/new?template=tool-request.md)
- 🐞 **오류 신고 / 개선 의견**: [이슈 열기](issues)
- 🔧 **코드로 기여**: [CONTRIBUTING.md](CONTRIBUTING.md)를 읽고 Pull Request를 보내 주세요.

목회 현장에서 "이런 게 있으면 좋겠다" 싶은 작은 도구가 있다면 언제든 알려 주세요. 비개발자 교역자분의 아이디어도 환영합니다.

## 라이선스

[MIT License](LICENSE) © 2026 joongsinpark

---

English: A small, growing collection of install-free web tools for church ministry and pastors. Everything runs in the browser; nothing you type is sent to a server. Tools are plain HTML/CSS/JS in the `docs/` folder, published with GitHub Pages from `main` → `/docs`. Ideas and pull requests are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
