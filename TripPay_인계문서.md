# TripPay 프로젝트 인계 문서

> 작성일: 2026-05-11
> 목적: 새 채팅 세션이 프로젝트 맥락을 완전히 이해하고 이어서 작업할 수 있도록 함
>
> **주의 — 이 문서는 2026-05-11 기준이고 그 뒤로 갱신되지 않았다.**
> 현재 상태와 운영 규칙은 `TripPay-app` 리포의 `CLAUDE.md` 를 봐야 한다.
> 특히 여기 적힌 JSONBin 백엔드는 2026-08-05 에 은퇴했고, 공유는 암호화 + Cloudflare Worker 로 바뀌었다.
> 이 문서는 "왜 이렇게 됐는지" 를 남겨 두려고 보관한다.

---

## 1. 프로젝트 개요

**Leo(GitHub: LeoInKang)**가 만드는 **단체 여행 공금 관리 앱 "TripPay"**.
- 한국어 앱. 단체 여행(골프/일반 모두)의 회비 납부 → 카드충전/환전 → 지출 → 정산 흐름을 관리.
- **범용 앱**임 (골프 전용 아님. 샘플 데이터만 골프 여행일 뿐, 골프 특화 기능/화면은 없음).
- 환전/카드충전/카드잔액 정산 + 공유 조합이 차별점.

### 두 개의 프로젝트가 병렬로 존재

**(A) TripPay 웹앱 (기존, 운영 중)**
- GitHub: `github.com/LeoInKang/travel-expense-app`
- 라이브: `https://leoinkang.github.io/travel-expense-app` (GitHub Pages)
- 로컬: `~/projects/apps/trippay/`
- 구조: 단일 `index.html` + `view.html`(참석자 공유용 읽기전용) + `og-image2.jpg`
- 백엔드: **JSONBin** (공유 여행 데이터 저장)

**(B) TripPay React Native 앱 (신규, 앱스토어 목표 — 현재 주 작업 대상)**
- GitHub: `github.com/LeoInKang/TripPay-app`
- 로컬: `~/projects/apps/TripPay-app/`
- Expo SDK 54, React Navigation (native-stack)
- 환경: Mac, Node v26.0.0, npm 11.12.1 (Homebrew 설치)
- 실행: `cd ~/projects/apps/TripPay-app && npm run web` → `localhost:8081`
- VS Code로 편집

---

## 2. 절대 지켜야 할 작업 규칙 (매우 중요)

1. **Claude는 GitHub에 직접 push 하지 않는다.** Leo가 모든 git add/commit/push를 직접 수행.
2. **파일은 반드시 `present_files` 도구로 outputs에 만들어 전달** (Python 파일처럼 채팅에서 다운로드 가능하게). 코드를 채팅 본문에 길게 붙여넣지 말 것 — Leo가 다운로드 방식을 선호함.
3. 파일 수정 후 항상 안내: 다운로드 → 해당 폴더에 복사 → git push 명령어 제공.
   ```bash
   cd ~/projects/apps/TripPay-app   # 또는 trippay
   git add .
   git commit -m "메시지"
   git push origin main
   ```
4. Leo는 한국어로 응답받기를 선호.
5. Leo는 iPhone Safari PWA + PC Chrome으로 테스트. 카카오톡/사파리 캐시가 매우 끈질김.
6. **AI 모델 전환 OK** — 대화 히스토리/메모리는 유지되나, Claude 컨테이너의 `/home/claude/` 파일은 세션 간 초기화됨.

---

## 3. 인증정보 (JSONBin) — ⚠️ 보안 이슈 진행 중

```
JBIN_MASTER = '$2a$10$M84LQ060lhSB33BwfG4On.rUU7tOFYSfy48QTeBp4hMfwDv/3yaIi'
JBIN_ACCESS = '$2a$10$3QGgPhLbKA0q/q.ZCZomLea1A1SrpThjPf2MJztF4GsnG.h4NaC6m'
```

**⚠️ 미해결 보안 문제 (다음 작업 후보 1순위):**
- 웹앱 `index.html` 1925~1926줄에 **JSONBin Master 키가 하드코딩**되어 있고 API 호출(`X-Master-Key`)에 사용 중.
- Git 히스토리 여러 커밋에도 Master/Access 키가 남아있음.
- TripPay 웹앱은 정적 사이트라 배포된 사이트 소스 보기로 **누구나 Master 키를 볼 수 있음** (repo private 여부 무관).
- Master 키는 JSONBin 계정 전체 읽기/쓰기/삭제 권한 → 누군가 데이터 삭제/변조 가능.
- 개인정보(계좌번호/전화번호)는 코드에 없음 (깨끗). "계좌 잔액" 같은 UI 라벨만 검출됨.

**합의된 해결 방향 (아직 미실행):**
1. 새 JSONBin 계정 생성 → 새 Master 키 확보 (기존 Master 키는 재발급 불가)
2. 읽기 전용/최소 권한 **Access 키** 발급해서 사용
3. 참석자 공유(view.html)용 bin은 **Public**으로 만들어 키 없이 읽기
4. **Master 키는 클라이언트 코드에서 완전 제거**
- 키 교체 후엔 git 히스토리의 옛 키는 무력화되므로 히스토리 정리는 덜 시급.
- 다음 단계: `sed -n '1920,2000p' index.html`로 JSONBin 로직 확인 후 안전 구조로 코드 수정 예정.

---

## 4. 웹앱(travel-expense-app) 작업 이력 — 전부 완료됨

- **탭 구조 (6개)**: 현황(home) / 회비(deposit) / 충전·환전(charge) / 지출(add) / 내역(list) / 정산(settle)
- 카카오톡 OG 이미지 캐시 문제 해결 (파일명+페이지명 둘 다 변경: share.html→share2.html→view.html, og-image.jpg→og-image2.jpg?v=2). 카카오 OG 캐시는 `developers.kakao.com/tool/clear/og`에서 수동 무효화 필요.
- 서비스워커 완전 제거 (GitHub Pages CDN 캐시로 stale 파일 전달되던 근본 원인).
- 사파리 클립보드 호환성 수정 (`document.execCommand('copy')` 폴백).
- 닫히지 않은 블록 주석(`/* ── JSONBin 공유 기능 ──` 에 `*/` 누락)이 핵심 함수들을 죽였던 버그 수정.
- 카드잔액 이전 폼 3-way 자동계산 (이전JPY + 반환원화 → 환율 자동).
- view.html (참석자 공유 읽기전용 페이지) 여러 차례 UI 개선 완료.

---

## 5. React Native 앱(TripPay-app) 작업 이력

### 완료된 것
- 환경 설정 (Expo, Node, 패키지 전부 설치 완료)
- 설치된 주요 패키지: `@react-navigation/native`, `@react-navigation/native-stack`, `@react-navigation/bottom-tabs`, `react-native-screens`, `react-native-safe-area-context`, `react-dom`, `react-native-web`, `@react-native-picker/picker`, `@react-native-community/datetimepicker`
- GitHub 레포 생성 및 초기 push 완료
- Git 설정 완료 (`git remote add origin https://github.com/LeoInKang/TripPay-app.git`)

### 현재 파일 구조 (`~/projects/apps/TripPay-app/`)
```
├── App.js                    ← Landing(대문) + Navigation 스택. 개발용 "🧪 샘플 데이터 로드" 버튼 있음
├── sampleData.js             ← 실제 일본 골프 투어 데이터 (2026-05-05)
├── components/
│   ├── Dropdown.js           ← (구버전 드롭다운, 현재는 BottomSheet/Segment로 대체됨)
│   ├── DateField.js          ← 날짜 선택. 웹은 input[type=date], 네이티브는 DateTimePicker
│   ├── BottomSheet.js        ← 아래에서 슬라이드 업하는 선택 시트 (참석자/결제자/필터용)
│   └── Segment.js            ← iOS 스타일 세그먼트 토글 (통화/결제수단용)
├── screens/
│   ├── SetupScreen.js        ← 새 여행 생성 폼 (국가 그리드 선택 등)
│   ├── MainScreen.js         ← 6탭 컨테이너. 웹앱식 헤더(TripPay·여행명 | 설정|히스토리|홈) + 상단 가로스크롤 탭바
│   └── tabs/
│       ├── HomeTab.js        ← 현황: 계좌/카드/현금 잔액 3카드 + 총지출/총입금 + 전체내역 타임라인
│       ├── DepositTab.js     ← 회비: BottomSheet(참석자)+Segment(통화)+DateField(날짜)
│       ├── ChargeTab.js      ← 충전/환전: 4개 서브탭(카드충전/현금환전/ATM인출/카드잔액이전) 각각 DateField
│       ├── AddTab.js         ← 지출: Segment(결제수단)+BottomSheet(결제자)+DateField. 외화/원화 폼 2개
│       ├── ListTab.js        ← 내역: BottomSheet(날짜/결제수단 필터) + 지출 리스트
│       ├── SettleTab.js      ← 정산: 공유버튼 + 여행경비요약 + 참석자별 정산 + 평균환율
│       └── ExpenseTab.js     ← (구버전, 현재 미사용. AddTab으로 대체됨)
```

### UI/UX 디자인 결정 (중요)
- 입력 폼은 **모달이 아니라 인라인 폼** (웹앱과 동일, 토스/카카오뱅크 스타일).
- 옵션 선택 UI는 **옵션 A 방식**으로 확정:
  - **참석자/결제자** (이름) → **BottomSheet** (아래에서 슬라이드 업)
  - **통화/결제수단** (2개 토글) → **Segment** (iOS 스타일)
  - **날짜** → **DateField** (캘린더)
  - **내역 필터(날짜/결제수단)** → **BottomSheet** (옵션 많아질 수 있어서)
- 배경색: 베이지 `#f0eee8` (웹앱과 동일)
- 회비 폼 레이아웃: 1줄(참석자|통화|회비), 2줄(날짜|메모)

### 해결된 주요 버그
- `sed`가 `0.toLocaleString` 같은 깨진 문법 생성한 것 → `(0).toLocaleString`으로 수정
- HomeTab NaN 버그: deposits는 `amount`가 아니라 `krwEquiv`/`amt` 필드 사용. `d.krwEquiv || d.amt || 0`으로 통일
- 엔화 회비납부(`cur:'LOCAL'`) 표시 및 잔액 계산:
  - **계좌 잔액** = 원화 회비만 합산 (LOCAL 회비 제외) − 충전krw − 환전krw − 원화지출 + 환급krw
  - **현금 잔액** = 환전 + ATM + **LOCAL 회비납부(¥3,190×2)** − 현금지출
  - LOCAL 회비는 화면에 `¥3,190` + `≈₩29,667`(원화환산) + `JPY` 배지로 표시 (웹앱과 동일)
- 검증된 정답값: 계좌 잔액 ₩200,362, 현금 잔액 ¥160 (웹앱과 일치)

### 필드명 규칙 (주의)
- deposits: `mem`, `cur`('KRW'|'LOCAL'), `amt`(원금액), `krwEquiv`(원화환산), `rate`, `date`, `note`
- charges/exchanges: `krw`, `local`, `rate`, `date`, `note`
- expenses: `name`, `amt`, `pay`(결제수단), `date`, `payer`, `note`
- atms: `local`, `date`, `note`
- refunds: `local`, `krw`, `rate`, `date`, `note`

---

## 6. 실제 샘플 데이터 (sampleData.js 기준)

- 여행: 일본 골프 투어, 2026-05-05~05-08 (3박4일), 야마구치현
- 멤버: 강&장, 유&신 (2팀)
- 결제수단: 트레블월렛, 현금
- 통화: JPY (¥), r100=true (100엔 단위 환율)
- 회비 6건 합계 3,259,334원 (원화 4건 + 05-08 엔화 ¥3,190×2)
- 충전 6건 합계 2,581,561원 → ¥276,968 (평균환율 ~929.5)
- 환전 1건: 418,077원 → ¥45,000 (929.06)
- 지출 14건 합계 ¥307,982 (~₩2,862,376)
- 특이사항: 렌트카 ¥38,170는 유&신 선결제 / 시모노세키골든은 현금 ¥19,000 + 카드 ¥27,750으로 2건 분리

JSON 원본 위치: `/mnt/user-data/uploads/TripPay_일본_골프_투어_2026-05-11.json` (업로드됨)

---

## 7. 현재 진행 상황 & 다음 할 일

### 방금까지 한 것
- 5개 탭 전부 BottomSheet + Segment + DateField 적용 완료 (DepositTab, ChargeTab, AddTab, ListTab)
- SettleTab을 웹앱과 동일 구조로 재작성 완료 (전달됨)
- 이 모든 파일은 `/mnt/user-data/outputs/`에 있었으나, 새 세션에서는 컨테이너 초기화로 사라짐 → **GitHub에서 받거나 다시 생성 필요**

### 다음 작업 후보 (우선순위 순)
1. **🚨 JSONBin Master 키 보안 조치** (3번 항목 참조) — 가장 시급
2. 데스크탑 앱 + 파일시스템 MCP 설정 (선택) — 현재 "다운로드→복사→push" 반복을 없애기 위함. Leo가 관심 보임. 설정법 안내는 이전 대화에 있음.
3. RN 앱 나머지 기능: 데이터 저장(AsyncStorage), 여행 데이터 가져오기/내보내기, 히스토리
4. (나중) 영수증 OCR — Leo가 "핵심 기능 완성 후"로 합의. expo-image-picker/expo-camera 필요.

### Leo가 거부/보류한 아이디어 (다시 제안하지 말 것)
- 실시간 환율 API (타이밍 불일치로 의미 없음)
- 협업 입력 (참석자 각자 입력 — 동기화/누락 문제)
- 다국가 통화 동시 지원 (사례 드묾)
- 카카오톡 정산 메시지 자동생성 (기존 URL 공유로 충분)
- 여행 유형 템플릿 (TripPay는 범용 앱)

---

## 8. 도구/환경 참고

- **JSONBin**: 공유 데이터 저장 백엔드 (api.jsonbin.io)
- **GitHub Pages**: 웹앱 호스팅 (무료 계정은 public repo만 Pages 가능. private 전환 시 404 — 자동 unpublish됨)
- **카카오 OG 디버거**: `developers.kakao.com/tool/debugger/sharing`, 캐시 클리어 `developers.kakao.com/tool/clear/og` (Leo가 직접 로그인해서 조작)
- **Claude in Chrome**: 라이브 사이트 테스트 및 JS 인젝션 디버깅에 사용 (가끔 연결 끊김 — 재시도하거나 로컬 확인으로 대체)
- 웹앱 디버깅: 브라우저 콘솔에서 `go('탭id')`, `Object.assign(TRIP, {...})`, `deposits.push({...})` 등으로 샘플 주입 가능. 탭 컨텐츠는 `p-home`, `p-deposit` 등의 id.
