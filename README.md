# 장기 운동 연구소 — 웹사이트

## 파일 구성

| 파일 | 설명 |
|------|------|
| `index.html` | 메인 랜딩페이지 |
| `janggi-quiz.html` | 장기 타입 진단 퀴즈 |
| `booklet.html` | 장기 운동 설명서 |

## 페이지 흐름

**랜딩 → 퀴즈 → 결과 → 카카오 채널 → 설명서 자동 발송**

## 수정 필요한 것

- `카카오 채널 URL`: `https://pf.kakao.com/_axfZEX` → 실제 채널 URL로 교체
- `janggi-quiz.html` 퀴즈 결과 이미지 저장 버튼의 URL도 실제 퀴즈 URL로 교체
- `index.html` 창시자 섹션 사진 자리에 실제 사진 추가

## GitHub Pages 배포

1. 이 폴더를 GitHub 레포지토리에 push
2. Settings → Pages → Source: main branch / root
3. `https://[username].github.io/[repo-name]` 으로 접속
