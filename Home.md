# [피그마 시안]
https://www.figma.com/file/KoO0LvNJQb5zRinKMuZPOL/FESP-Team11_Final-Project?type=design&node-id=0-1&mode=design&t=LL3zJLbKDGJaJj44-0

# [ERD]
https://dbdiagram.io/d/656ea3c256d8064ca062e160
<img width="805" alt="스크린샷 2023-12-05 오후 2 36 11" src="https://github.com/bomlang/FESP01-BABA/assets/61110237/7b829e63-0f8d-41c6-a19a-3b24697fca97">


# [기술 스택]
## React
- Vite
- JavaScript

## CSS
- styled component

## 라이브러리
- 타입 체크 : TypeScript
- 애니메이션 : 리액트 스프링 또는 framer-motion
- 통신 : TanStack Query
- 불변성 관리 : immer
- 상태 관리 : zustand

## 데이터베이스
- subabase

## 배포
- netlify

# [커밋 컨벤션]
- Feat : 새로운 기능을 추가한 경우에 사용되며, 코드베이스에 새로운 기능이나 기능 개선이 도입되었음을 나타냅니다.
- Fix : 버그를 수정한 경우에 사용되며, 코드베이스에 있는 오류나 결함을 해결했음을 나타냅니다.
- Design : CSS 등 사용자 UI 디자인 변경
- Modify : 코드를 수정하거나 변경한 경우에 사용. ex) 함수명이나 변수명등을 수정할 때에 사용.
- Refactor : 코드 리팩토링 → 기존 코드의 구조를 변경하거나 개선하여 가독성, 유지보수성, 성능을 향상시키는 작업  
- Docs : README문서 수정 또는 코드 주석을 추가/수정하거나, 사용자 매뉴얼을 작성하는 등의 작업
- Merge : 브랜치 간에 코드를 통합하고 최신 변경 사항을 반영하는 데 사용
- Test : 테스트 코드, 리펙토링 테스트 코드 추가, Production Code(실제로 사용하는 코드) 변경 없음  
- Chore : 빌드 업무 수정, 패키지 매니저 수정, 패키지 관리자 구성 등 업데이트, Production Code 변경 없음
- Rename : 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
- Remove : 파일을 삭제하는 작업만 수행한 경우

# [코딩 컨벤션]
- 폴더명 : 소문자
- 파일명 : 컴포넌트(PascalCase), 그외(camelCase)
- 함수명 : camelCase
- 변수명 : camelCase | boolean : is+변수명 ex) isShow
- 함수 : 화살표 함수
- 비동기 통신 : async, await
- 컴포넌트 내보내기(기본) : export default function 함수명() {}