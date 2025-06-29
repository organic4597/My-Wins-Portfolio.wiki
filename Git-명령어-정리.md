
# Git 명령어 및 개념 정리

## 1. Git 기본 명령어

### git init
- 새로운 Git 저장소 생성
```bash
git init
```

### git add
- 변경된 파일을 스테이징 영역(Stage)에 추가
```bash
git add 파일명
git add .  # 모든 변경 파일 추가
```

### git commit
- 스테이징된 파일을 로컬 저장소에 기록
```bash
git commit -m "커밋 메시지"
```

### git status
- 작업 디렉터리와 스테이징 영역 상태 확인
```bash
git status
```

### git log
- 커밋 히스토리 출력
```bash
git log
git log --graph [--online] #로그를 그래프로 보기 [요약해서 보기]
```

### git diff
- 변경 내용 비교
```bash
git diff          # 워킹 디렉터리와 스테이지 차이
git diff --staged # 스테이지와 마지막 커밋 간 차이
```

---

## 2. 과거 상태로 돌아가기

### git reset
- 커밋 또는 스테이징 상태를 이전으로 되돌림
```bash
git reset HEAD~1        # 가장 최근 커밋 취소 (변경사항 보존)
git reset --hard HEAD~1 # 최근 커밋 및 변경사항 모두 삭제
```

### git checkout
- 브랜치나 파일을 특정 커밋 상태로 되돌리기
```bash
git checkout 브랜치명 # 브랜치 변경
git checkout -- 파일명  # 파일을 마지막 커밋 상태로 되돌림
```

---

## 3. 브랜치 관리

### git branch
- 브랜치 생성 및 목록 확인
```bash
git branch           # 브랜치 목록
git branch 브랜치명  # 새 브랜치 생성
```

### git checkout -b
- 브랜치 생성 후 즉시 전환
```bash
git checkout -b feature/login
```

### git merge
- 다른 브랜치를 현재 브랜치에 병합
```bash
git merge 브랜치명
```

### git branch -d
- 브랜치 삭제
```bash
git branch -d 브랜치명
```

---

## 4. 브랜치 충돌 및 병합

### 충돌 해결
- 병합 중 충돌이 발생하면 파일 내 충돌 영역 수정 후 커밋

### 3-Way Merge
- 공통 조상, 현재 브랜치, 병합 대상 브랜치 세 방향 비교

---

## 5. 임시 저장과 복원

### git stash
- 변경사항을 임시로 저장
```bash
git stash
git stash list
git stash apply      # 마지막 stash 적용
git stash pop        # 적용 후 stash 제거
```

---

## 6. 원격 저장소 관리 (GitHub 등)

### 원격 저장소 추가 및 초기화
```bash
git remote add origin https://github.com/user/repo.git
git push -u origin main
```

### 동기화 (push, pull, fetch)
```bash
git push            # 로컬 → 원격
git pull            # 원격 → 로컬 병합
git fetch           # 원격의 변경사항만 가져오기 (병합은 직접)
```

### SSH 설정
- GitHub에 SSH 키 등록 후 비밀번호 없이 접속
```bash
ssh-keygen
# ~/.ssh/id_rsa.pub 키를 GitHub SSH 설정에 등록
```

---

## 7. 태그(tag)

### 기본 사용법
```bash
git tag v1.0
git tag -a v1.1 -m "릴리즈 버전"
git show v1.1
```

### 원격 저장소에 태그 푸시
```bash
git push origin v1.1
git push --tags
```

---

## 8. Rebase

### git rebase
- 브랜치를 직선적으로 재정렬
```bash
git rebase main
```

- 충돌 발생 시 수동 해결 후:
```bash
git rebase --continue
```

---

## 9. Git Flow (프로젝트 흐름 관리 전략)

### Git Flow 기본 전략
- `main`: 제품 배포용
- `develop`: 개발 통합용
- `feature/*`: 기능 개발
- `release/*`: 릴리즈 준비
- `hotfix/*`: 긴급 수정

### 명령어 흐름 예시
```bash
git checkout -b feature/login develop
# 작업 후
git checkout develop
git merge feature/login
```

---

## 부가 개념 요약

### Stage Area
- `git add`로 올린 임시 저장 구역

### Working Copy / Index / Repository
- Working Copy: 실제 작업 파일
- Index (Stage): `add`한 상태
- Repository: `commit`으로 저장된 기록

### pull vs fetch
- `pull`: 가져오고 자동 병합
- `fetch`: 가져오기만 함, 병합은 수동

### 원격 저장소의 원리
- 로컬 저장소와 연결된 서버 저장소
- `remote`, `push`, `fetch`, `pull` 등으로 동기화
