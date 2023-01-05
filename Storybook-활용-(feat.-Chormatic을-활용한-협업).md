Table of content

[2. Chormatic](https://github.com/yulpumta-clone-team/Co-nect/wiki/Storybook-%ED%99%9C%EC%9A%A9-(feat.-Chormatic%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%98%91%EC%97%85)#1-5-%EC%97%AC%EC%A0%84%ED%9E%88-%EB%82%A8%EC%9D%80-%EB%AC%B8%EC%A0%9C%EC%A0%90)
- [2-1. 자동 CI환경 만들기](https://github.com/yulpumta-clone-team/Co-nect/wiki/Storybook-%ED%99%9C%EC%9A%A9-(feat.-Chormatic%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%98%91%EC%97%85)#1-5-%EC%97%AC%EC%A0%84%ED%9E%88-%EB%82%A8%EC%9D%80-%EB%AC%B8%EC%A0%9C%EC%A0%90)

[3. 고민 및 개선사항](https://github.com/yulpumta-clone-team/Co-nect/wiki/Storybook-활용-(feat.-Chormatic을-활용한-협업)#3-고민-및-개선사항)

[1. 스토리북을 사용한 컴포넌트 주도 개발](https://github.com/yulpumta-clone-team/Co-nect/wiki/Storybook-%ED%99%9C%EC%9A%A9-(feat.-Chormatic%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%98%91%EC%97%85)#1-%EC%8A%A4%ED%86%A0%EB%A6%AC%EB%B6%81%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%9C-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%A3%BC%EB%8F%84-%EA%B0%9C%EB%B0%9C)

- [1-1. 스토리 북을 사용하게 된 이유](https://github.com/yulpumta-clone-team/Co-nect/wiki/Storybook-%ED%99%9C%EC%9A%A9-(feat.-Chormatic%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%98%91%EC%97%85)#1-1-%EC%8A%A4%ED%86%A0%EB%A6%AC-%EB%B6%81%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B2%8C-%EB%90%9C-%EC%9D%B4%EC%9C%A0)
- [1-2. FE 컴포넌트 단위 개발을 적용해보자!](https://github.com/yulpumta-clone-team/Co-nect/wiki/Storybook-%ED%99%9C%EC%9A%A9-(feat.-Chormatic%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%98%91%EC%97%85)#1-1-%EC%8A%A4%ED%86%A0%EB%A6%AC-%EB%B6%81%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B2%8C-%EB%90%9C-%EC%9D%B4%EC%9C%A0)
- [1-3. 프로젝트에서 적용한 방식](https://github.com/yulpumta-clone-team/Co-nect/wiki/Storybook-%ED%99%9C%EC%9A%A9-(feat.-Chormatic%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%98%91%EC%97%85)#1-3-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EC%97%90%EC%84%9C-%EC%A0%81%EC%9A%A9%ED%95%9C-%EB%B0%A9%EC%8B%9D)
- [1-4. 프로젝트에 적용하면서 겪은 문제점](https://github.com/yulpumta-clone-team/Co-nect/wiki/Storybook-%ED%99%9C%EC%9A%A9-(feat.-Chormatic%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%98%91%EC%97%85)#1-4-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EC%97%90-%EC%A0%81%EC%9A%A9%ED%95%98%EB%A9%B4%EC%84%9C-%EA%B2%AA%EC%9D%80-%EB%AC%B8%EC%A0%9C%EC%A0%90)
- [1-5. 여전히 남은 문제점](https://github.com/yulpumta-clone-team/Co-nect/wiki/Storybook-%ED%99%9C%EC%9A%A9-(feat.-Chormatic%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%98%91%EC%97%85)#1-5-%EC%97%AC%EC%A0%84%ED%9E%88-%EB%82%A8%EC%9D%80-%EB%AC%B8%EC%A0%9C%EC%A0%90)

[2. Chormatic](https://github.com/yulpumta-clone-team/Co-nect/wiki/Storybook-%ED%99%9C%EC%9A%A9-(feat.-Chormatic%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%98%91%EC%97%85)#2-chormatic)
- [2-1. 자동 CI환경 만들기](https://github.com/yulpumta-clone-team/Co-nect/wiki/Storybook-%ED%99%9C%EC%9A%A9-(feat.-Chormatic%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%98%91%EC%97%85)#2-1-%EC%9E%90%EB%8F%99-ci%ED%99%98%EA%B2%BD-%EB%A7%8C%EB%93%A4%EA%B8%B0)

<hr />

# 1. 스토리북을 사용한 컴포넌트 주도 개발

## 1-1. 스토리 북을 사용하게 된 이유

저희 프로젝트에서 스토리북을 사용하기 전 FE 개발 단계는 크게 두 가지 문제가 있었습니다. 

### 문제1 : 번거로운 개발 과정

UI를 개발하기 위해서 react 전체 코드를 실행시켜야했습니다. 전체 코드를 npm start 명령어로 실행시킨 뒤, 해당 컴포넌트가 있는 위치까지 이동해서 UI를 확인해야 했습니다. 

정적인 UI가 아니라 `API 요청에 따른 상태 변화`(로딩중, 에러)나 `조건에 따른 상태 변화`를 포함한 UI라면 해야 할 일은 배가 됩니다. 변수를 직접 조작하고, 네트워크 속도를 느리게 해서 로딩 UI를 확인하거나, 에러 상태를 반환하게 해 에러 UI를 확인해야 했습니다. 

이러한 조작 과정에서 코드를 수정하면 변경된 UI를 확인하기 위해 새로고침을 하거나 react를 다시 실행시켜야 하는 번거로움은 컸습니다. 

### 문제2: 페이지 단위 개발

스토리북을 사용하기 전 FE는 페이지 단위로 개발이 진행되었습니다. 공통 로직 (api 연결, custom hooks 개발 등등)을 제외한 UI 개발을 하기 위해 도메인 별로 파트를 나누어(유저관련, 팀 관련) 개발했습니다. 페이지 단위 개발은 장점보다는 단점이 두드러졌습니다. 도메인과 상관없이 반복되는 UI(버튼, 인풋박스 등)를 각자 만드는 경우가 많았습니다. 한 명의 작업이 완료될 때까지 기다렸다가 해당 컴포넌트를 쓰기에는 `개발 단위가 크다`보니 다른 한 명이 기다리는 시간이 길어졌습니다. 

페이지 단위 개발의 가장 큰 단점은 `재사용에 대해 무관심`하게 된다는 점이라고 느꼈습니다. GNB(Global navigation bar)와 같은 특정 컴포넌트가 아니라면 페이지 담당자가 전담해서 개발하기 때문에 재사용성 혹은 커스텀을 위한 설계에 대한 생각을 하지 못했습니다. 

## 1-2. FE 컴포넌트 단위 개발을 적용해보자!

이러한 고민을 가지고 개발하던 도중 Storybook에 대해서 알게되었습니다. 

> StoryBook은 Components 와 State UI를 구성하여 모든 주요 View 레이어에 대한 UI 개발, 테스트 및 문서를 구성합니다 - [공식문서](https://storybook.js.org/)

스토리 북이란 컴포넌트 기반의 view를 위한 독립적인 UI를 제공하는 개발도구입니다. 저희 팀에서는 컴포넌트 개발 현황을 확인하고 문서화하기 위해 사용했지만, 그 외 다른 다양한 활용방법이 있습니다. (스토리북에 대한 소개가 아니기 때문에 자세한 소개는 넘어가겠습니다😅 )

### 문제1 해결: 스토리를 통한 개발환경 개선

**순수한 view**

스토리북은 UI컴포넌트를 독립적인 환경을 제공해줍니다. react 프로젝트 전체를 다시 실행시키지 않고 storybook만 실행키는 것만으로도 개발과정의 번거로움이 많이 줄었습니다. 스토리북은 `스토리(story)라고 불리는 특정 상태에 따른 컴포넌트 UI`를 제공합니다. 여러 상태에 따른 스토리(story)를 작성해두면 같은 컴포넌트에서 여러 상태에 따라 달라지는 UI를 확인하기 위해 변수를 하나하나 조작할 필요가 없어졌습니다!

<img width="209" alt="stoires" src="https://user-images.githubusercontent.com/71386219/210719446-1527e5f0-398d-4b38-9594-fce978c057d0.png">


스토리를 관리리하다보면 자연스럽게 `순수한 UI 컴포넌트를 분리`하게 되었습니다. API요청이 포함된 컴포넌트 혹은 (지역) 상태 관리 로직이 섞여 있는 컴포넌트를 스토리로 사용하다보면 여러 에러 메시지로 인해 스토리로 사용할 수 없었습니다. `하나의 컴포넌트가 API요청, 상태 관리 등의 다양한 일을 하는게 원인`이었습니다. 스토리북은 개발하고 있는 프로젝트와 독립된 환경이기 때문에 적상적인 작동을 위한 mocking이 필요합니다. 스토리북에서 제공하는 [에드온](https://storybook.js.org/docs/react/configure/storybook-addons)을 통해 이와 같은 문제를 해결할 수도 있지만 저희 팀은 보다 근본적인 질문을 통해 문제를 해결해봤습니다. 

> “하나의 컴포넌트가 너무 많은 일은 하는 게 아닐까?”

“단일 책임 원칙”이라는 유명한 리팩토링 원칙과 같은 맥락입니다. return문에 jsx가 있는 react 컴포넌트에서 js와 html을 완벽하게 분리할 수 는 없지만, 하나의 컴포넌트라도 `js로직이 있는 부분과 view(jsx)를 나누어 설계`할 수 있었습니다. 

**피그마의 컴포넌트의 동기화**

피그마에 디자이너 분이 만들어주신 컴포넌트별 상황에 맞는 스토리를 작성할 수 있었습니다. 에러 상황, hover, disable 등 상태에 따른 UI를 스토리를 만들어 관리하면서 디자이너분과 작업상황을 공유할 수 있었습니다.

<img width="694" alt="design1" src="https://user-images.githubusercontent.com/71386219/210719655-3f978b1b-e1cb-4c50-9660-192b08a263c2.png">

<img width="853" alt="design2" src="https://user-images.githubusercontent.com/71386219/210719646-1b90e73f-21b8-45b7-be93-146772cf4db7.png">

### 문제2 해결: 컴포넌트 단위 개발

스토리북을 사용하면서 컴포넌트를 기반으로 개발하게 되었습니다. 작은 단위의 컴포넌트를 만들고 조합하는 방식으로 개발하다보니 다음과 같은 장점이 이었습니다.

<img width="1049" alt="component" src="https://user-images.githubusercontent.com/71386219/210719717-9b49f2e7-bc1c-4a2a-a10c-98e22ff34a9d.png">

**재사용성 및 추상화**

Button, TextInput, SelectInput, TextArea 등의 도메인과 상관없는 컴포넌트들은 여러 페이지에서 사용해야 했습니다. 여러 곳에서 쓰이기 때문에 한 번 만들 때 재사용성을 고려해 적절하게 추상화해야 했습니다. 적절하게 추상화된 컴포넌트로 여러 페이지에서 반복되는 코드를 줄일 수 있었습니다. 또한, 다른 팀원이 작업한 내용이더라도 쉽게 이해하고 사용할 수 있었습니다. 

```jsx
<SelectInput
  name="job"
  label="직업"
  placeHolder="직업"
  defaultOption={jobOptions[0]}
  options={jobOptions}
  value={inputValues.job}
  onChange={onChangeHandlerWithSelect}
/>
<TextInput
  name="slogan"
  label="슬로건"
  placeholder="슬로건"
  value={inputValues.slogan}
  onChange={onChangeHandler}
  isError={isSloganValidateError}
  helperText={validateError.slogan}
/>
```

**컴포넌트 폴더 구조와 페이지 폴더의 관계 확립**

재사용성 고려한 컴포넌트 개발은 폴더 간 구조를 명확히 하는데 도움이 되었습니다. 

```bash
└── src
    ├── components # component들을 모아놓은 폴더
    │     ├── Common # 비즈니스 로직과 관계없이 범용적으로 사용하는 컴포넌트
    │     │   ├── Button
    │     │   └── CheckInput
    │     │ # 비즈니스 로직과 관련있는 특정 페이지에서 사용하는 컴포넌트 
    │     ├── TeamCard
    │     └── UserCard
    ├── pages # 컴포넌트를 조합하여 만든 route에서 사용하는 페이지

```

## 1-3. 프로젝트에서 적용한 방식

앞서 언급한 내용처럼 스토리북을 사용하면서 `순수한 UI 컴포넌트`를 분리하기 위해 노력했습니다. 

```bash
.
└── Component
    ├── Component.stories.jsx
    ├── Component.style.js
    └── index.jsx
```

컴포넌트 구조가 깊어지게 되거나, 컴포넌트 내부에서 API 호출이나 상태 관리 로직을 사용해야하는 경우 아래와 같이 `순수한 view로 최대한 분리`하면서 사용했다. 

```bash
.
└── Component
    ├── Component.stories.jsx # Component.view.jsx를 Import해서 사용
    ├── Component.style.js
    ├── Component.view.jsx
    └── index.tsx
```

## 1-4. 프로젝트에 적용하면서 겪은 문제점

여러 컴포넌트를 조합해서 페이지를 만들 때, 해당 페이지에 대한 스토리를 만들면서 문제가 생겼습니다. 

몇몇 컴포넌트들은 순수한 view가 아닌 내부에서 api를 호출하고 있었는데,  페이지 스토리를 만들 때 api가 포함된 컴포넌트를 사용하다보니 api 관련 에러가 발생했습니다. 이처럼 `API를 포함한 컴포넌트의 스토리`를 만들 때도 문제가 발생했습니다. 

TextInput처럼 모든 상태를 외부에서 넘겨받는 컴포넌트라면 문제가 되지 않았습니다. 아래와 같이 외부 상태에 따라 스토리를 작성할 수 있기 때문입니다. 

```jsx
export const Default = Template.bind({});
Default.args = {
  name: 'Default',
  placeholder: 'Default',
};

export const WithError = Template.bind({});
WithError.args = {
  name: 'Error',
  placeholder: 'Error',
  isError: true,
  helperText: '에러 입니다.',
};
```

하지만 `컴포넌트 내부 조건에 따라 UI를 변경`해야할 때 문제가 발생했습니다.

<img width="841" alt="com2" src="https://user-images.githubusercontent.com/71386219/210719986-d17d6a84-ec5a-4baa-969a-919fbf08e298.png">

A영역과 B영역 모두 <TechStackSelectInput /> 내부에서 호출되는 api 상태에 따라 UI가 변동됩니다. B영역에 표시되는 서비스에 등록된 기술스택을 호출하는 api이기 때문에 api를 컴포넌트 외부로 두면 응집도가 떨어진다고 생각했습니다. 

![ezgif com-gif-maker](https://user-images.githubusercontent.com/71386219/210720144-3682db18-0a1f-48a6-acae-d131ea5a30fa.gif)

### MSW와 연동하여 API 의존성 주입하기

컴포넌트 내부에서 어쩔 수 없이 API를 요청하는 경우 msw addon을 사용하기로 했습니다. Mocking API를 위해 MSW를 사용하고 있는 상황에서 쉽고 빠르게 적용할 수 있었습니다. 

**설치**

```bash
npm i -D msw-storybook-addon
```

```jsx
// .storybook/main.js
// 생략
import { initialize, mswDecorator } from 'msw-storybook-addon';

// Initialize MSW
initialize();

export const decorators = [
  mswDecorator,
  (Story) => (
    <Story />
  ),
];
```

**사용법**

`src/mocks/handler` 에서 export하고 있는 msw handler를 storybook에서 사용하기

```jsx
import handlers from 'mocks/handlers';
import TechStackSelectInput from './index';

export default {
  title: 'Component/TechStackSelectInput',
  component: TechStackSelectInput,
  parameters: {
    msw: handlers,
  },
  layout: 'fullscreen',
};

// 생략
```

## 1-5. 여전히 남은 문제점

위와 같은 과정을 통해 UI 개발 과정도 향상되고 컴포넌트에 대한 고민을 할 수 있었습니다. 하지만 아직까지 개발한 UI를 팀원간 공유하는 과정에서 불편한 점이 있었습니다. 

- PR보낼 때 UI를 확인하기 위해 해당 레포를 로컬로 받아와서 직접 확인해야 한다.
- 디자이너 분께 개발 진행 상황을 전달할 방법이 부족하다.

# 2. Chormatic

어떻게 하면 팀원들간 UI개발 진행 상황을 쉽게 공유할 수 있을까 고민하던 도중 [[스토리북-공식문서](https://storybook.js.org/docs/react/sharing/publish-storybook)](https://storybook.js.org/docs/react/sharing/publish-storybook)에서 배포를 통해 공유할 수 있는 방법을 소개해둔 문서를 발견했습니다. 여러 방법이 있지만 공식문서에서 소개된 방법이 기술을 가장 잘 활용하는 방법이라고 생각했습니다. 

공식문서에서 [[Chormatic](https://www.chromatic.com/?utm_source=storybook_website&utm_medium=link&utm_campaign=storybook)](https://www.chromatic.com/?utm_source=storybook_website&utm_medium=link&utm_campaign=storybook)을 권장하고 있었습니다. 무료이면서 설치방법 및 배포 방법도 [공식문서](https://storybook.js.org/docs/react/sharing/publish-storybook) 친절히 나와있어 쉽게 적용할 수 있었습니다. 자세한 설치 방법은 [공식문서](https://storybook.js.org/docs/react/sharing/publish-storybook)에 상세히 나와 있어 생략하겠습니다. 

## 2-1. 자동 CI환경 만들기

저희 팀에서 choromatic을 활용한 방법은 github action을 통한 자동 배포입니다. 공식문서를 참고해 github action을 활용하여 develop브랜치에 push 및 pull request를 보낼 때 (front폴더가 변경되었다면) 자동으로 chromatic이 실행되게 했습니다. 

**github action** 

```jsx
# .github/workflows/chromatic.yml

# Workflow name
name: 'Chromatic'

# Event for the workflow : action을 수행할 브랜치와 상황
on:
  push:
    branches: ['develop'] 
  pull_request:
    branches: ['develop']

# List of jobs
jobs:
  chromatic-deployment:
    # Operating System
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: webapp
    # Job steps
    steps:
      - uses: actions/checkout@v1
      - name: Setup Node
        uses: actions/setup-node@v2
        with:
          node-version: '16'
      - name: npm install
        run: npm install
        # 👇 Runs npm in ./frontend
        working-directory: webapp
      - name: npm run build-storybook
        run: npm run build-storybook
        # 👇 Runs npm in ./frontend
        working-directory: webapp
        # 👇 Adds Chromatic as a step in the workflow
      - name: Publish to Chromatic
        uses: chromaui/action@v1
        # Chromatic GitHub Action options
        with:
          # 👇 Chromatic projectToken, refer to the manage page to obtain it.
          workingDir: webapp
          projectToken: ${{ secrets.CHROMATIC_PROJECT_TOKEN }}
```

**develop 브랜치에 PR 보낼 때 CI 자동화**

<img width="1353" alt="build" src="https://user-images.githubusercontent.com/71386219/210720326-523ed8a3-bc44-4626-a8c9-fd301b6257e9.png">
<img width="932" alt="pr1" src="https://user-images.githubusercontent.com/71386219/210720339-91b37904-df01-4837-ba73-8bbd143fc54b.png">


# 3. 고민 및 개선사항

- 추상화 및 재사용성에 대한 고민, : 너무 많은 옵션을 주다보니 하나의 컴포넌트를 개발하는데 시간이 오래걸리기도 한다.
- 현재는 스토리북 배포 용으로 사용하고 있는데 다양한 기능이 많았다. chromatic의 UI PR기능 , 브라우저마다 UI 확인

# 참고자료

[스토리북 공홈](https://storybook.js.org/tutorials/design-systems-for-developers/react/ko/introduction/)

[[번역]Storybook 6.0](https://medium.com/@songc/%EB%B2%88%EC%97%AD-storybook-6-0-b7d0653fd97b)](https://medium.com/@songc/%EB%B2%88%EC%97%AD-storybook-6-0-b7d0653fd97b)
