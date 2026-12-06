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
| 01 | **예배 순서 타임테이블** | 각 순서의 소요 시간을 넣으면 시작 시각 기준 예상 시각과 전체 종료 시각을 계산하고, 표를 복사해 팀과 공유 | [열기](site/tools/01-worship-timer/index.html) |

> 목록은 매일 하나씩 늘어납니다. 새 도구는 `site/tools/NN-tool-name/`에 추가되고 위 표와 [포털 페이지](site/index.html)에 함께 등록됩니다.

### Day 01 · 예배 순서 타임테이블 (Worship Order Timetable)

예배·행사 순서를 미리 정리해 두고 싶을 때 쓰는 계산기입니다.

- 순서 이름과 소요 시간(분)만 입력 → 각 순서의 **시작·종료 예상 시각**과 **전체 종료 시각** 자동 계산
- 시작 시각 변경 시 전체 표가 즉시 다시 계산
- **표를 텍스트로 복사**해 카카오톡·문자·메신저로 팀에 공유
- 브라우저에 자동 저장되어, 창을 닫아도 다음에 그대로 이어서 사용
- 휴대폰·인쇄 모두 대응

## 저장소 구조

```
ministry-toolkit/
├── .github/
│   ├── ISSUE_TEMPLATE/tool-request.md   # 도구 아이디어 제안 템플릿
│   └── workflows/pages.yml              # main 푸시 시 GitHub Pages 자동 배포
├── site/                                # 배포되는 정적 사이트 (Pages 루트)
│   ├── index.html                       # 도구 포털 (한국어/English)
│   ├── assets/style.css
│   └── tools/
│       └── 01-worship-timer/index.html  # Day 1 도구
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## 로컬에서 실행하기

빌드 과정이 없습니다. `site/index.html`을 브라우저로 열면 바로 동작합니다.

조금 더 실제 환경과 같게 확인하려면 저장소 루트에서:

```bash
python3 -m http.server 8000 --directory site
# 브라우저에서 http://localhost:8000 접속
```

## 새 도구 추가하기

1. `site/tools/NN-tool-name/index.html` 파일을 만듭니다 (순수 HTML/CSS/JS).
2. `site/index.html`의 도구 목록에 카드를 추가합니다.
3. 이 README의 도구 목록 표에 한 줄 추가합니다.
4. `main`에 푸시하면 GitHub Pages로 자동 배포됩니다.

자세한 규칙은 [CONTRIBUTING.md](CONTRIBUTING.md)를 봐 주세요.

## 기여하기 (Contributing)

- 💡 **필요한 도구 제안**: [도구 제안 이슈](issues/new?template=tool-request.md)
- 🐞 **오류 신고 / 개선 의견**: [이슈 열기](issues)
- 🔧 **코드로 기여**: [CONTRIBUTING.md](CONTRIBUTING.md)를 읽고 Pull Request를 보내 주세요.

목회 현장에서 "이런 게 있으면 좋겠다" 싶은 작은 도구가 있다면 언제든 알려 주세요. 비개발자 교역자분의 아이디어도 환영합니다.

## 라이선스

[MIT License](LICENSE) © 2026 joongsinpark

---

English: A small, growing collection of install-free web tools for church ministry and pastors. Everything runs in the browser; nothing you type is sent to a server. Tools are plain HTML/CSS/JS, deployed to GitHub Pages on every push to `main`. Ideas and pull requests are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
