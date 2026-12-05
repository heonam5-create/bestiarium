베스티아리움 한글판 — 새 깃허브 저장소 만들기 & 카카오톡 원클릭 실행

1) 저장소 만들기
   github.com 로그인 → 오른쪽 위 [+] → New repository
   - Repository name: bestiarium
   - Public 선택 → [Create repository]

2) 파일 올리기 (이 압축을 푼 파일들을 저장소 맨 위에 그대로)
   만든 저장소 화면 → "uploading an existing file" 링크(또는 Add file → Upload files)
   ※ 웹 업로드는 한 번에 100개 파일까지라서 3번에 나눠 끌어다 놓고 각각 [Commit changes]:
     ① index.html, app.js, styles.css, og.jpg, .nojekyll + assets 폴더 안의 bgm·sfx·heroes·cards_ko 폴더
     ② assets 안의 cards·dice 폴더
     ③ assets 안의 tiles·tokens 폴더
   (폴더째 끌어다 놓으면 assets/... 구조가 그대로 유지됩니다. PC 브라우저에서 하는 걸 추천)
   이 README 파일은 안 올려도 됩니다.

3) 깃허브 페이지 켜기
   저장소 → Settings → 왼쪽 Pages → Source: Deploy from a branch
   → Branch: main / (root) → [Save]
   1~2분 뒤 접속:  https://heonam5-create.github.io/bestiarium/

4) 카카오톡 원클릭 실행
   - 게임 메뉴의 노란 [💬 카카오톡으로 공유] → 공유창에서 카카오톡 → 친구 선택
   - 친구는 카톡 미리보기 카드(영웅 4명 그림)를 누르면 설치 없이 바로 게임이 열립니다.
   - 위 주소를 카톡에 그냥 붙여넣어도 같은 카드가 뜹니다.

5) (선택) 카카오 피드 카드 + "게임 바로 시작" 버튼으로 보내기
   developers.kakao.com → 내 애플리케이션 → JavaScript 키 복사
   → 플랫폼 > Web 사이트 도메인에 https://heonam5-create.github.io 등록 (다른 게임에서 등록했으면 생략)
   → index.html 의  <meta name="kakao-js-key" content="">  따옴표 안에 키 붙여넣고 다시 업로드

※ 저장소 이름을 bestiarium 이 아닌 다른 이름으로 하면 index.html 안의 주소 3곳(game-url, og:image, og:url)을 바꿔야 합니다.
