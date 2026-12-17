# 만다라트 플래너

만다라트 목표표, 메모, 일정 캘린더를 하나로 합친 개인 목표 관리 웹 서비스입니다.
메모와 일정을 8개 세부 목표 중 하나에 연결하고, 같은 색으로 표시해 목표와 일상을 이어 줍니다.

- 배포 URL: https://mandalart-planner-pi.vercel.app
- 과목: 데이터 리터러시 기초 (2026 가을학기) 과제 4
- 문서: [`docs/PRD_and_AI_Report.pdf`](docs/PRD_and_AI_Report.pdf) (PRD와 AI 개발 보고서)

## 프로젝트 개요

목표 앱, 메모 앱, 캘린더 앱이 따로 있으면 "이 일정이 어떤 목표를 위한 것인지"가 끊어집니다.
이 서비스는 9×9 만다라트로 목표를 쪼갠 뒤, 메모와 일정을 세부 목표에 연결해 한 화면에서 진행 상황을 확인하게 해 줍니다.
주요 사용자는 시험, 자격증, 취업을 준비하는 대학생과 자기계발을 시작하는 사람입니다.

## 주요 기능

| 섹션 | 기능 |
| --- | --- |
| 만다라트 | 9×9 표 편집, 세부 목표 자동 동기화(중앙 블록과 바깥 블록 가운데), 실천 칸 완료 체크, 세부 목표별 진행률 |
| 메모 | 메모 저장과 삭제, 세부 목표 연결, 목표별 필터 |
| 캘린더 | 월간 달력, 날짜별 일정 추가·완료·삭제, 시간과 목표 연결 |
| 공통 | 탭 내비게이션(주소의 #mandalart, #memo, #calendar와 연동), 목표별 색상 연결, 브라우저 자동 저장, 스마트폰 대응, 시스템 다크 모드 대응 |

## 기술 스택

- HTML, CSS, JavaScript (프레임워크와 빌드 과정 없음)
- 데이터 저장: 브라우저 localStorage (백엔드와 데이터베이스 없음)
- 글꼴: Google Fonts의 IBM Plex Sans KR
- 배포: Vercel

## 로컬에서 실행하기

별도 설치가 필요 없습니다.

1. 저장소를 내려받습니다.
   ```bash
   git clone https://github.com/huisinmun/mandalart-planner.git
   cd mandalart-planner
   ```
2. `index.html` 파일을 브라우저로 엽니다. 더블클릭하면 됩니다.

간단한 로컬 서버로 열고 싶다면 아래 명령 중 하나를 사용합니다.

```bash
python3 -m http.server 8000
# 또는
npx serve .
```

그다음 브라우저에서 `http://localhost:8000` 으로 접속합니다.

## 폴더 구조

```
.
├── index.html                    # 앱 전체 (HTML, CSS, JavaScript)
├── README.md
└── docs/
    └── PRD_and_AI_Report.pdf     # PRD 및 AI 개발 보고서
```

## 배포 방법 (Vercel)

1. 이 저장소를 GitHub에 올립니다.
2. vercel.com에 GitHub 계정으로 로그인한 뒤 **Add New → Project** 에서 이 저장소를 Import 합니다.
3. Framework Preset은 **Other**, Build Command와 Output Directory는 비워 두고 **Deploy** 를 누릅니다.
4. 배포가 끝나면 나오는 주소를 이 README의 배포 URL에 입력합니다.

## 알려진 한계

- 데이터는 사용 중인 브라우저에만 저장되어 다른 기기와 동기화되지 않습니다.
- 스마트폰에서는 만다라트 칸이 작아 긴 문장은 줄여 적는 것이 좋습니다.
- 데이터 내보내기, 알림, 반복 일정은 아직 구현하지 않았습니다.

## AI 활용

Claude(Anthropic)의 도움을 받아 코드를 작성하고, 디자인을 개선하고, 브라우저 자동 테스트로 버그를 수정했습니다.
사용한 프롬프트와 수정 내역은 `docs/PRD_and_AI_Report.pdf` 에 정리되어 있습니다.
