# Code Convention

## import

- `command + shift + p` ⇒ organize imports 를 활용하여 import 문들을 정렬함을 기본으로 합니다.

## Code Style

- 변수 선언 시 `const`를 기본값으로 합니다, `let`은 재할당이 필요한 경우에만 사용합니다.
- 주석은 설명하고자 하는 대상의 위에 쓰되, 간략하게 작성합니다.
- img 태그에 alt를 한글로 필수적으로 작성합니다.
- 최대한 약어 사용을 지양하고 명시적으로 작성합니다. (ex. `submitBtn`(X), `submitButton`(O))
- 컴포넌트는 export default로, 다른 요소는 export로 내보냅니다.
- [ES7+ React/Redux/React-Native snippets](https://marketplace.visualstudio.com/items?itemName=dsznajder.es7-react-js-snippets)의 `rafce`스니펫을 템플릿을 기본으로 컴포넌트를 생성합니다.

```
//rafce

import React from "react";

const Test = () => {
  return <div>Test</div>;
};

export default Test;
```

## Naming

- Component 파일명은 PascalCase를 사용합니다. (ex. `Header.tsx`, `CookieBanner.tsx`)
- Non-Component 파일명은 camelCase를 사용합니다. (ex. `cookieHelper.ts`, `fetchApi.ts`)
- 속성명은 camelCase를 사용합니다. (ex. `className`, `onClick`)
- 변수명은 camelCase를 사용합니다.
- 이름을 통해 쓰임새를 알 수 있도록 합니다. (20자 미만, 직관적이게)
- boolean 타입의 경우, is 또는 has 접두사를 사용합니다. (ex. `isCustomer`, `hasProduct`)
- 이미지 이름은 피그마 디자인 파일명 기준으로 작성합니다.
  - 공통 이미지 : `public/image/common`
  - 페이지 내 이미지 : `public/image/페이지명`
  - 공통 아이콘 : `public/icon/common`
  - 페이지 내 아이콘 : `public/icon/페이지명`
