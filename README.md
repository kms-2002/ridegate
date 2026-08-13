# RideGate (라이드게이트)

전동킥보드 탑승 전 **재인증**과 **헬멧 착용 확인**을 거치게 하는 안전 인증 서비스 프로토타입입니다. 순수 HTML/CSS/JavaScript로 만든 모바일 웹 앱 데모예요.

## 미리보기

- `index.html` — GitHub Pages 배포용 진입점
- `ridegate.html` — 동일한 앱 (개발용 원본)

## 주요 화면

- **대시보드**: 재인증·헬멧확인 상태, 캠퍼스 인근 사고 현황(샘플 데이터) 표시
- **본인·면허 재인증**: 안면 인식, 운전면허 대조, 최근 이용 이력 확인 (무면허 이용 차단 데모 포함)
- **헬멧 착용 확인**: AI 카메라로 헬멧 착용 여부를 판별하고, 미착용 시 대여를 제한

## 실행 방법

별도 설치나 빌드 과정 없이, `index.html` 파일을 브라우저에서 바로 열면 됩니다.

```bash
git clone https://github.com/kms2002/ridegate.git
cd ridegate
start index.html   # Windows
# 또는 open index.html  (macOS)
```

## 배포

GitHub Pages로 배포되어 있습니다:

```
https://kms2002.github.io/ridegate/
```

(저장소 Settings → Pages 에서 활성화 필요)

## 기술 스택

- Vanilla HTML / CSS / JavaScript (프레임워크 없음)
- 모든 데이터는 화면 시연을 위한 샘플 값입니다.
