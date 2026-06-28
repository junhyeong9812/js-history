# JavaScript 변천사 아카이브

JavaScript의 역사를 **언어 진화 + 런타임 + 생태계 + 프레임워크**로 정리한 문서 모음이다. 10일 만에 만들어진 언어가 어떻게 ES6로 거듭나고, 서버(Node)로 나가고, 프론트엔드 프레임워크 생태계를 이뤘는지를 다룬다. 모든 문서는 한국어. (자매: `java-history`·`python-history`·`rust-history`)

## 구성

| # | 문서 | 주제 |
|---|------|------|
| 01 | [탄생 ~ ES5](01-탄생-ES5.md) | Eich 10일(1995)·ECMAScript 표준화·ES4 좌초·AJAX·ES5(2009) |
| 02 | [ES6 ~ 현대](02-ES6-모던.md) | ES2015 대변혁·연간 릴리스·async/await·TC39 stage |
| 03 | [Node 런타임](03-Node-런타임.md) | Node(2009)·npm·io.js·Deno·Bun·엣지 런타임 |
| 04 | [비동기 진화](04-비동기-진화.md) | 콜백지옥→Promise→async/await·이벤트루프·마이크로태스크 |
| 05 | [빌드·생태계](05-빌드-생태계.md) | 모듈(ESM)·번들러(webpack→Vite)·Babel·TypeScript·npm/pnpm |
| 06 | [프레임워크 진화](06-프레임워크-진화.md) | jQuery→Angular→React/Vue·상태관리·SSR·시그널·RSC |

## 읽는 법

01→02는 *언어*, 03은 *런타임 확장*, 04는 *비동기 모델*, 05는 *도구*, 06은 *프레임워크*. 04·06은 corpus의 `에러-부재-표현`·`동시성-제어`·frontend 문서와 직접 이어진다.

> 큰 줄기: **브라우저 스크립트 → ES6로 진짜 언어 → Node로 서버 진출 → 빌드·타입 생태계 → 프레임워크는 `UI = f(state)`로 수렴(반응성·렌더 위치의 진화).**
