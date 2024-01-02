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
> 

[코드 리뷰 in 뱅크샐러드 개발 문화 | 뱅크샐러드](https://blog.banksalad.com/tech/banksalad-code-review-culture/)