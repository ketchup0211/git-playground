# 🎮 Git 놀이터 — 눌러 보며 익히는 커밋과 브랜치

> 작성일: 2026년 12월 21일 · 작성: 이참 ([@ketchup0211](https://github.com/ketchup0211))

**배포 페이지:** https://ketchup0211.github.io/git-playground/

![Git 놀이터 미리보기](./preview.png)

---

## 무엇을 할 수 있나요?

버튼을 눌러 Git의 동작을 직접 체험하는 한국어 연습장입니다.
커밋은 점으로, 브랜치는 색깔 갈래로 그려지고, 파일 변경이
작업 폴더 → 스테이징 → 로컬 저장소 → GitHub로 옮겨 가는 모습을 함께 보여 줍니다.

- **기록하기**: `git add`, `git commit`, `git status`, `git restore`
- **브랜치**: `git switch -c`, `git switch`, `git merge`, `git merge --abort`
- **GitHub와 주고받기**: `git push`, `git pull`, GitHub 웹에서 고친 커밋 받아 오기
- **충돌 해결**: 양쪽에서 같은 곳을 고치면 충돌이 나고, 남길 내용을 골라 add → commit
- **커밋 지도**: 점을 누르면 그 커밋에서 바뀐 내용(diff)이 보입니다.
- 다음에 해 볼 일을 알려 주는 안내, 창 순서 바꾸기, 휴대폰 화면 지원

## 만든 계기

새싹(SeSAC) 「Git·GitHub 기초 및 버전관리」 수업(2026.12.21) 내용을 정리하며,
add·commit·push·pull이 '어디서 어디로' 움직이는지 직접 눌러 보며 이해할 수 있는
인터랙션 도식을 만들고 싶어 체험 페이지로 만들었습니다.

- 학습 정리: [Computer-Vision-with-SeSAC / 02_Git_GitHub](https://github.com/ketchup0211/Computer-Vision-with-SeSAC/tree/main/02_Git_GitHub/summary)

## 기술

- Claude를 활용한 바이브 코딩으로 만들었습니다.
- `index.html` 한 파일(HTML·CSS·JavaScript), 빌드 도구·라이브러리 없음
- 글꼴(IBM Plex, Galmuri)만 외부(Google Fonts, jsDelivr)에서 불러옴
- 실제 Git을 단순화한 체험입니다. 여기서는 양쪽이 같은 파일을 서로 다르게 고치면 충돌로 보지만,
  실제 Git은 줄 단위로 비교해서 서로 다른 곳을 고쳤다면 알아서 합칩니다.

### 로컬에서 보기

`index.html` 파일을 더블클릭하면 브라우저에서 바로 열립니다.

> 이 페이지는 Claude를 활용한 바이브 코딩으로 만들었습니다.
