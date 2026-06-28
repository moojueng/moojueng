# 야근 탈출 디펜스

Phaser 3로 만든 단일 HTML 액션 서바이벌 게임입니다. 외부 이미지 없이 `index.html` 하나로 실행됩니다.

## VS Code Live Server 설치 및 실행

1. VS Code를 엽니다.
2. 왼쪽 Extensions 탭을 클릭합니다.
3. `Live Server`를 검색합니다.
4. Ritwick Dey가 만든 Live Server 확장을 설치합니다.
5. 이 폴더를 VS Code에서 엽니다.
6. `index.html`을 우클릭하고 `Open with Live Server`를 누릅니다.
7. 브라우저에서 게임이 열리면 플레이합니다.

대체 실행 방법:

```powershell
python -m http.server 5500 --bind 127.0.0.1
```

실행 후 브라우저에서 아래 주소를 엽니다.

```text
http://127.0.0.1:5500/index.html
```

## GitHub Pages 무료 배포 방법

1. GitHub 저장소 페이지에서 `Settings`로 이동합니다.
2. 왼쪽 메뉴에서 `Pages`를 선택합니다.
3. `Build and deployment`의 Source를 `Deploy from a branch`로 설정합니다.
4. Branch를 `main`, 폴더를 `/root`로 선택하고 저장합니다.
5. 잠시 뒤 아래 주소에서 게임이 실행됩니다.

```text
https://moojueng.github.io/moojueng/
```

## 현재 구현된 게임

- 이동: WASD 또는 방향키
- 공격: 마우스 클릭 또는 스페이스바
- 목표: 90초 생존
- 적: 회사 상사, 야근 폭탄
- 아이템: 휴식 회복, 보너스 점수
- 최고 점수: 브라우저 localStorage 저장
