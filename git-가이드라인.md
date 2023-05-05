# git 가이드라인

### **✨[ GIT 작업 순서]✨**

명령어 입력할 때마다 잊어버려서 기록할 겸 정리한 내용 공유드립니다!

**0️⃣**

**git checkout develop 하고 git pull**

```
git checkout develop
```

```
git pull
```

**1️⃣**

**새 기능 구현 전 git feature 브랜치 생성**

```
git checkout -b feature/{기능명} develop
```

**2️⃣**

**작업 후 commit**

(commit convention 맞추기)

(작업 단위 세분화하여 여러번 commit 가능)

**3️⃣**

**모든 기능 구현이 다 됐다면 git push**

```
git push
```

**4️⃣**

**push 했다면, github 레파지토리 웹사이트로 접속하여 pull request 작성**

(git 특강에서 배운 대로 작성 권장)

(합쳐질 branch는 develop으로 설정)

**5️⃣**

**pull request 허용되면 1에서 만든 feature 브랜치 삭제**

```
git branch -d feature/{기능명}
```

(편집됨)

---

# git-guidelines

Git 협업을 위해 commit message convention과 branch naming을 정리한 저장소입니다.

협업을 위해 아래 README를 읽고 템플릿과 룰을 적용 부탁드립니다. 😊

# 📌 Git Commit Message Format

협업 시 일관된 commit message 작성을 위해 템플릿을 이용합니다.

commit message format은 [[AngularJS commit message format](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#commit)](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#commit)을 따릅니다.

## #️⃣ 템플릿 적용 방법

### ✅ 1. 프로젝트 적용

1. 모든 프로젝트를 global로 적용하는 경우, **사용자 HOME 디렉토리** 에 생성한다.

`touch ~/.gitmessage.txt`

1. 현재 프로젝트에만 적용하는 경우, **프로젝트 루트 경로** 에 생성한다.

`touch .gitmessage.txt`

### ✅ 2. 템플릿 작성

위에서 생성한 `gitmessage.txt`의 내용을 작성합니다.

이때 현재 repository에 있는 `.gitmessage.txt` 파일 내용 혹은 아래 코드를 복사하여 붙여넣습니다.

- gitmessage.txt

### ✅ 3. git config를 template으로 설정하기

1. 모든 프로젝트를 global로 적용하는 경우

`git config --global commit.template ~/.gitmessage.txt`

1. 현재 프로젝트에만 적용하는 경우

`git config commit.template .gitmessage.txt`

### ✅ 4. (활용) commit message 작성

위 과정에서 git commit message를 config로 등록해주어, 템플릿 내용을 바탕을 commit message를 작성할 수 있다.

1. 터미널(git bash) 이용하는 경우
    - `git add` 다음에 `git commit` 명령어를 입력하면 vi 편집기가 열리면서 커밋 메시지 템플릿을 확인할 수 있다.
    - 템플릿의 맨 앞에 `#` 있는 부분은 주석 부분이니 이를 제외하고, 빈 줄에 주어진 템플릿에 따라 commit message를 작성한다.
2. VSCode 이용시
    - add 한 후 'commit'버튼을 클릭하면 `COMMIT_EDITMSG`창이 열리며 commit message를 편집할 수 있다.

vi 편집시에는 `i`를 눌러 편집 모드를 활성화하여 commit message를 작성가능하다. 작성 후에는 `:wq`를 눌러 커밋을 저장한다.

- 작성 예시

## #️⃣ 주의 사항 🌟

- commit message template에도 작성했듯이, `<타입> : <제목>`형식으로 작성 부탁드립니다.
    - `<타입> : <제목>`은 필수 사항이며, 그 외 본문과 꼬릿말은 선택사항입니다.
    - `제목`은 50자 이내의 영문으로 작성을 권고합니다.
        - 제목 짓기에 어려움이 있다면 `ChatGPT` 사용을 추천드립니다.
- 코드 작업 시, 한 번에 많은 양을 commit하기 보다는 **작업 단위** 로 나누어 commit 부탁드립니다.
    - 오류 발생, 잘못된 코드 push 등을 했을 때, 이전의 작업 상태로 돌아가려면 작업 단위로 저장하면 코드 관리에 편리합니다.
- git revert와 reset 하는 과정이 없도록 합니다.

# 📌 Git branch Rule

## #️⃣ 브랜치 종류

branch 종류를 크게 5개로 나누었습니다.

1. `Main branch`
    - 기본 브랜치로 사용하며, 언제나 배포 가능한 상태로 유지
2. `develop branch`
    - `main` 브랜치에서 분기한 **개발 브랜치** 로, **새로운 기능 개발, 버그 수정** 등의 작업을 진행
3. `feature branch`
    - `develop` 브랜치에서 분기한 **기능 개발 브랜치** 입니다.
    - **각 개발자는 자신이 담당한 기능을 개발하기 위해 feature 브랜치를 만들어 작업합니다.** 작업이 완료되면 develop 브랜치로 merge 합니다.
    - 🌟 **Naming Convention** : `git checkout -b feature/{function} develop`
        - ex. `git checkout -b feature/login develop`
4. `release branch`
    - `develop` 브랜치에서 분기한 **배포 준비 브랜치** 입니다.
    - QA, 테스트 등의 작업을 진행합니다. 이후 main 브랜치와 develop 브랜치로 merge합니다.
5. `hotfix branch` :
    - main 브랜치에서 분기한 긴급 수정 브랜치입니다.
    - 버그 수정이나 보안 이슈 등이 발생했을 때 사용합니다. 이후 main 브랜치와 develop 브랜치로 merge합니다.

## #️⃣ 주의 사항 🌟

> ! 개발 초기의 단계에서는 다음 규칙은 꼭 지켜주시길 바랍니다 !
> 
- `Main`브랜치의 경우 배포 가능한 상태의 코드이므로, **바로 코드를 push하는 일이 없도록** 합니다.
- 개발은 개발 브랜치인 `develop`을 중점으로, 각자 맡은 개발 파트를 이름으로 하는 새로운 `feature branch`를 만들어 작업합니다.
    - 작업 후에는 `pull request`를 통해 동료에게 코드리뷰를 요청한 후 완료되면 **해당 branch는 삭제** 합니다.
    - 코드 리뷰의 경우 필수 사항은 아니지만, 코드 퀄리티를 위해 요청드립니다.