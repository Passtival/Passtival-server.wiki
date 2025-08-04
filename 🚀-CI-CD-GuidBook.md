### 📌 CI/CD란?

CI/CD란 Continuous Integration, Continuous Deployment

직역하면 지속적인 통합, 지속적인 배포입니다.

쉽게 이해하자면 테스트(Test), 통합(Merge), 배포(Deploy)의 과정을 자동화 하는 것을 의미합니다.

---

### 🚀 CI/CD Flow

Develop → Commit → Build → ~~Test~~ → Deploy

---

### 🛠️ CI/CD Tools

- **`Github Actions`**
- **`Jenkins`**
- Circle CI
- Travis CI
- 등등

---

### Github Actions

- 로직을 실행시킬 수 있는 일종의 **컴퓨터**라고 생각하면 됩니다.

**`개발자`** → 커밋 → **`GitHub`** → 실행 → **`Github Actions`** → 배포 → **`AWS EC2`**

---

### Github Actions 기본 문법

- .github/workflows/**`deploy.yml`**

```yaml
name: GitHub Actions 실행시켜보기
on:
  push:
    branches:
      - main

jobs:
  My-Deploy-Job:
    runs-on: ubuntu-latest
    
    steps:
      - name: Hello World 찍기
        run: echo "Hello World"

```

- **`name`** workflow의 이름

![image.png](https://www.notion.so/image/attachment%3Aed7f2ad4-c6d8-4af1-934b-2ee2b7d4d74f%3Aimage.png?table=block&id=245cfc97-4b23-808f-9491-d1b70703166c&spaceId=e48bc152-3d6f-4c41-9f8a-890a2eb7d7f5&width=2000&userId=10ad872b-594c-811a-8235-00025ff05797&cache=v2)

- **`on`** 이벤트 : 실행되는 시점을 설정, main이라는 브랜치에 push 될 때 아래 Workflow를 실행.
- **`jobs`** : 하나의 Workflow는 1개 이상의 Job으로 구성된다. 여러 Job은 기본적으로 병렬적으로 수행.
- **`My-Deploy-Job`** : Job 이름( 사용자 지정 )
- **`runs-on` :** ubuntu 환경 / 가장 최신 버전(latest), 운영체제 선택
- **`steps`** : 특정 작업을 수행하는 가장 작은 단위, Job은 여러 Step들로 구성
- **`name`** : steps 이름
- **`run`** : linux 명령어