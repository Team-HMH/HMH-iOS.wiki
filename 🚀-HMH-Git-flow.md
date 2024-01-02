## 1️⃣ Branch

> **default 브랜치 : develop**
> 

### Branch 전략
![gitbranch](https://github.com/Team-HMH/HMH-iOS/assets/68178395/4f14b24e-ea22-42d0-a6e9-6d6147971b46)


1. 각자 작업할 브랜치를 `develop`에서 생성합니다. 
- 작업이 길어질 경우, 1) develop checkout 2) Merge develop into `내 브랜치`
- 내 브랜치에 develop에 머지된 사항들이 업데이트 된다고 생각하면 됩니다!
1. 작업이 끝난 후 Pull Request를 통해  2개의 Approve를 받은 브랜치를 `develop`에 merge합니다.
1. Release Version을 업데이트할 때 `main` 브랜치를 사용합니다. 


```swift
main - release 관리 
develop - 머지용 (default)
feat - 각자 사용하는 브랜치
```

### 브랜치 네이밍 규칙

`prefix` /`#issueNumber`/ `작업한 view`

- 폴더링
- 이슈번호
- 작업 요약
- 예시

```swift
feat/#1-calendarView
```

## 2️⃣ 이슈

- `**필수` : Assignees(본인), Labels, Project, MileStone 설정 필수**
- **이슈 생성 후 Project의 status, priority, Size를 설정해주세요!**

### Prefix

- [Feat] → 기능 구현
- [Style] → 커스텀 뷰 짜기
- [Fix] → 오류 고치는 것 / 수정용
- [Set] → 세팅할 시
- [Network] → api 붙일때
- 작업 설명

```bash
---
name: "🩷 issue template"
about: Zoe의 새로운 이슈 추가
title: "[Feat] description"
labels: [🩷 지희]
assignees: Zoe929

---

## 💡 About
<!--무엇에 관한 이슈인지 소개해주세요.-->
```

## 3️⃣ Pull Request

### PR 규칙

- Feat [#이슈번호] 작업 설명
- 2개의 Approve를 받을 경우 merge (본인이 직접 merge)

[Feat [#4] 커스텀 네비게이션 바 구현 by Zoe0929 · Pull Request #5 · DO-SOPT-APP3-Airbnb/Airbnb-iOS](https://github.com/DO-SOPT-APP3-Airbnb/Airbnb-iOS/pull/5)

```bash
## 작업 내용
작업한 내용 쓰기

## PR Point
설명이 필요한 코드나 논의가 필요한 부분을 작성합니다.
코드 넣을 때는 permaLink 사용해보기 

## 스크린샷
Gif나 스크린샷 필수로 넣어주세요.

## 이슈넘버
issue: #이슈넘버 
```

## 4️⃣ 커밋 컨벤션

```swift
[prefix/#이슈넘버] 뷰 이름 - 작업 설명
ex. [Feat/#12] Home - 서치바 레이아웃
```

- prefix와 함께 이슈 넘버를 기재해주세요!

### Prefix

- Set
- Feat
- Chore
- Add
- Delete
- Fix
- Refactor
- 프리픽 뒤에 정확히 내가 무엇을 했는지 적기

## 5️⃣ 코드리뷰

> **커뮤니케이션 비용을 줄이기 위한 Pn 룰**
> - **P1: 꼭 반영해주세요 (Request changes)**
>리뷰어는 PR의 내용이 서비스에 중대한 오류를 발생할 수 있는 가능성을 잠재하고 있는 등 중대한 코드 수정이 반드시 필요하다고 판단되는 경우, P1 태그를 통해 리> 뷰 요청자에게 수정을 요청합니다. 리뷰 요청자는 p1 태그에 대해 리뷰어의 요청을 반영하거나, 반영할 수 없는 합리적인 의견을 통해 리뷰어를 설득할 수 있어야 합니다.
> - **P2: 적극적으로 고려해주세요 (Request changes)**
> 작성자는 P2에 대해 수용하거나 만약 수용할 수 없는 상황이라면 적합한 의견을 들어 토론할 것을 권장합니다.
> - **P3: 웬만하면 반영해 주세요 (Comment)**
> 작성자는 P3에 대해 수용하거나 만약 수용할 수 없는 상황이라면 반영할 수 없는 이유를 들어 설명하거나 다음에 반영할 계획을 명시적으로(JIRA 티켓 등으로) 표현할 것을 권장합니다. Request changes 가 아닌 Comment 와 함께 사용됩니다.
> - **P4: 반영해도 좋고 넘어가도 좋습니다 (Approve)**
> 작성자는 P4에 대해서는 아무런 의견을 달지 않고 무시해도 괜찮습니다. 해당 의견을 반영하는 게 좋을지 고민해 보는 정도면 충분합니다.
> - **P5: 그냥 사소한 의견입니다 (Approve)**
> 작성자는 P5에 대해 아무런 의견을 달지 않고 무시해도 괜찮습니다.
[코드 리뷰 in 뱅크샐러드 개발 문화 | 뱅크샐러드](https://blog.banksalad.com/tech/banksalad-code-review-culture/)