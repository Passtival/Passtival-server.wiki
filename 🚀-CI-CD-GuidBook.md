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

- **`on`** 이벤트 : 실행되는 시점을 설정, main이라는 브랜치에 push 될 때 아래 Workflow를 실행.
- **`jobs`** : 하나의 Workflow는 1개 이상의 Job으로 구성된다. 여러 Job은 기본적으로 병렬적으로 수행.
- **`My-Deploy-Job`** : Job 이름( 사용자 지정 )
- **`runs-on` :** ubuntu 환경 / 가장 최신 버전(latest), 운영체제 선택
- **`steps`** : 특정 작업을 수행하는 가장 작은 단위, Job은 여러 Step들로 구성
- **`name`** : steps 이름
- **`run`** : linux 명령어

```yaml
name: deploy.yml
on:
  push:
    branches:
      - dev

jobs:
  My-Deploy-Job:
    runs-on: ubuntu-latest

    steps:
      - name: Hello World 찍기
        run: echo "Hello World"

      - name: 여러 명령어 문장 작성하기
        run: |
          echo "Good"
          echo "Morning"

      - name: GitHub Actions 자체에 저장되어 있는 변수 사용해보기
        run: |
          echo $GITHUB_SHA
          echo $GITHUB_REPOSITORY

      - name: 아무한테 노출이 되면 안되는 값
        run: |
          echo ${{ secrets.MY_NAME }}
          echo ${{ secrets.MY_HOBBY }}

```

- **`GITHUB_SHA`:** 커밋 고유 키
- **`GITHUB_REPOSITORY`:** 레포지토리명
- **`secrets.MY_HOBBY` `ecrets.MY_NAME`:** Github Actions **`Secret`** 사용하면 ***로 출력

---