# 🧚 Team Rule

- 13:00 ~19:00 은 큰 일이 없는 이상 게더 타운 및 줌에 상주합니다.
    - 아프면 꼭 말해요! 🤧
- 13:00 ~ 13:30 은 데일리 미팅을 합니다.
    - 오늘 무엇을 할 건지 (필수)
    - 현재 나의 상태 (필요하면)
        - 내가 지금 뭘 고민하고 있는지
        - 내 컨디션 (아프면 아프다고 꼭…)
- 18:30 ~ 19:00 까지 마무리 미팅을 합니다.
    - 오늘 무엇을 했는지 (필수)
    - 궁금하거나 고민이 되는 내용 공유  (필요하면)
- 회의 및 스몰톡은 필요할 때마다 진행합니다.
- 기본적으로 주중에 작업을 완수하려 노력합니다.
- 주말은 스페어처럼 사용 → 추가적으로 시간을 더 쓰고 싶다면 주말을 이용합니다.
- 의견은 자유롭게 제시하며, 제시한 사람의 의견을 주의 깊게 경청합니다.

## [Github] PR 및 ISSUE Rule, Commit message

- 코드 수정 및 PR 시
    - 프론트엔드 최소 1명 approve (백엔드 팀원은 1명이 지정되어 approve 합니다.)
    - 백엔드 최소 1명 approve (프론트엔드 팀원은 1명이 지정되어 approve 합니다.)
- PR은 최대한 양식에 맞춰서 작성합니다.
- Commit message 는 commit message 룰에 맞춰 작성합니다.

# 〽️ Git Branch 전략
- `type/브랜치 목적` 형식으로 브랜치 이름을 작성합니다.
    - 예시) fix/quests-api, feat/userProfile …
- `git-flow`를 사용한다.
![image](https://github.com/ingame-app/ingame/assets/85404190/2dc85610-e41a-4a07-8b37-66a8022fc17e)

# 💌 Commit Message
1. 적절한 커밋 접두사 작성
1. 커밋 메시지 내용 작성
1. 내용 뒤에 이슈 (#이슈 번호)와 같이 작성하여 이슈 연결

[FE/BE] 🔧 Conf: 초기 환경 설정 (#1)

|접두사|설명|
|:--|:--|
|Feat:|새로운 기능 구현|
|Add:|에셋 파일 추가|
|Fix:|버그 수정|
|Docs:|문서 추가 및 수정|
|Style:|스타일링 작업|
|Refactor:|코드 리팩토링 (동작 변경 없음)|
|Test:|테스트|
|Deploy:|배포|
|Conf:|빌드, 환경 설정|
|Chore:|기타 작업|

# 🔮 Naming 규칙
* 상수 : CAPITAL_SNAKE_CASE

* 변수/함수 : camelCase

* 클래스/컴포넌트/인터페이스 : PascalCase

* [Front, Server] 상위 디렉토리명 : camelCase

* [Front] 하위 컴포넌트 디렉토리명 : PascalCase

* [Server] 디렉토리 구조 : 도메인 - 레이어 구조

## 적용 예시
```javascript
복사

`상수`

const MY_NAME = 'thomas';

`변수, 함수`

const roomNumber = 3;
const getYourData = ()=> console.log("hello world");

`클래스, 컴포넌트, 인터페이스 예시`

class Person{}

const Person = () => {}

interface Person{}
```

## Front-End 디렉토리 구조
```javascript
├── assets
│   └── button-icon.png
├── components
│   └── Chat
│       ├── Chat.tsx
│       ├── index.ts
│       └── style.ts
├── contexts
│   └── userContext.tsx
├── pages
│   └── Main
│       ├── Main.tsx
│       ├── index.ts
│       └── style.ts
├── styles
│   ├── GlobalStyle.tsx
│   └── Theme.tsx
├── utils
│   └── utils.ts
├── App.tsx
└── index.tsx
```

## Back-End 디렉토리 구조
```javascript
├── auth
│   ├── auth.controller.ts
│   ├── auth.model.ts
│   ├── auth.service.ts
│   ├── auth.repository.ts
│   └── auth.dto.ts
│       

```