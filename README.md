# StudyCore — 설치 가이드

## 파일 구성
```
studycore/
├── index.html      ← 앱 본체
├── manifest.json   ← PWA 설정
├── sw.js           ← 오프라인 지원
├── icon-192.png    ← 앱 아이콘
└── icon-512.png    ← 앱 아이콘 (큰 것)
```

---

## 🚀 안드로이드에 설치하는 법

PWA는 HTTPS 서버에서만 설치 가능해.  
가장 쉬운 방법: **GitHub Pages (무료)**

### 1단계 — GitHub 계정 만들기
https://github.com 에서 회원가입

### 2단계 — 새 저장소 만들기
1. "New repository" 클릭
2. 이름: `studycore`
3. Public 선택
4. Create repository

### 3단계 — 파일 업로드
1. "uploading an existing file" 클릭
2. 이 폴더 안의 파일 5개 전부 드래그
3. "Commit changes" 클릭

### 4단계 — GitHub Pages 활성화
1. Settings → Pages
2. Source: "Deploy from a branch"
3. Branch: main / (root)
4. Save

### 5단계 — 안드로이드에서 설치
1. Chrome으로 `https://[내계정].github.io/studycore` 접속
2. 주소창 오른쪽 "···" → "홈 화면에 추가"
3. 설치 완료 🎉

---

## 💻 윈도우에 설치하는 법

같은 주소를 Chrome이나 Edge로 열고:
- Chrome: 주소창 오른쪽 ⊕ 아이콘 클릭 → "설치"
- Edge: "···" → "앱" → "이 사이트를 앱으로 설치"

---

## 📱 기능

| 기능 | 설명 |
|------|------|
| **홈** | 현재 블록 + 남은 시간 카운트다운 |
| **시간표** | A/B데이 전체 일정 + 현재 블록 표시 |
| **소음** | 화이트/브라운/핑크/빗소리 |
| **설정** | 시간표 편집 및 초기화 |

---

## ⚙️ 시간표 수정

앱 내 설정(⚙️) → A데이/B데이 편집  
블록 이름과 시작·종료 시간 수정 가능  
저장하면 앱에 즉시 반영됨
