# Welcome to CharFlyer Wiki
CharFlyer 프로젝트에 대해 자세히 알아보고 싶으면 오른쪽 사이드 바를 확인해 주세요 !

이 문서에선 기초적인 정보를 명시하고 있습니다.

참고 사항 https://velog.io/@movie/Github-Github-Wiki-%EC%93%B0%EA%B8%B0

## 폴더 구조
```c
📁src {root}
  ┕ 📁app
    ┕ 📁_component // app의 component
    ┕ 📁_styles  // 전역 스타일 변수
    ┕ 📁(route)
      ┕ 📁routeFolder // 각 페이지 폴더
        ┕ 📁_components // 각 페이지의 component
        ┕ 📄page.tsx
    ┕ 📁(api)
      ┕ 📁api
        ┕ 📁routeFolder // 각 라우터 폴더
          ┕ 📄route.ts
    ┕ 📄page.tsx // app의 page
    ┕ 📄layout.tsx // 전역 layout
  ┕ 📁frontend // 프론트엔드 사용
    ┕ 📁constants
    ┕ 📁types
    ┕ 📁utils
  ┕ 📁backend // 백엔드 사용
    ┕ 📁constants
    ┕ 📁schemas
    ┕ 📁utils
```

## 커밋 컨벤션
[커밋 컨벤션](https://lee-ju-0.tistory.com/23)

### Subject Rule
태그 | 제목
-- | --
Feat : | 새로운 기능 추가
Fix : | 버그 수정
Docs : | 문서 수정
Style : | 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
Refactor : | 코드 리펙토링
Test : | 테스트(테스트 코드 추가, 수정, 삭제, 비즈니스 로직에 변경이 없는 경우)
Chore : | 위에 걸리지 않는 기타 변경사항 (빌드 스크립트 수정, assets image, 패키지 매니저 등)
Design : | CSS 등 사용자 UI 디자인 변경
Comment : | 필요한 주석 추가 및 변경
Init : | 프로젝트 초기 생성
Rename : | 파일 혹은 폴더명 수정하거나 옮기는 경우
Remove : | 파일을 삭제하는 작업만 수행하는 경우

### Footer Rule
Issue Tracker | 설명
-- | --
Fixes : | 이슈 수정중(아직 해결되지 않은 경우)
Resolves : | 이슈를 해결한 경우
Ref : | 참조할 이슈가 있을 때 사용
Related to : | 해당 커밋에 관련된 이슈 번호(아직 해결되지 않은 경우)