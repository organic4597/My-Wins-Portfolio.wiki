
# 리눅스 기본 명령어 정리

## pwd (Print Working Directory)
- 현재 작업 중인 디렉터리의 전체 경로를 출력

---

## mkdir (Make Directory)
- 새 디렉터리를 생성

**옵션**
- `-p`: 부모 디렉터리까지 한 번에 생성

**예시**
```bash
mkdir myfolder
mkdir -p a/b/c
```

---

## ls (List)
- 파일/디렉터리 목록 출력

**옵션**
- `-l`: 상세 정보  
- `-a`: 숨김파일 포함  
- `-h`: 사람이 읽기 쉬운 크기  
- `-R`: 재귀적으로 하위 디렉터리까지

---

## cd (Change Directory)
- 디렉터리 변경

**예시**
```bash
cd /etc
cd ~
cd ..
```

---

## tree
- 디렉터리 구조를 트리 형태로 출력

**옵션**
- `-L n`: n단계까지 출력  
- `-a`: 숨김파일 포함

**예시**
```bash
tree -L 2
```

---

## cp (Copy)
- 파일 또는 디렉터리 복사

**옵션**
- `-r`: 디렉터리 복사  
- `-i`: 덮어쓰기 전 확인  
- `-v`: 복사 중 파일 표시

**예시**
```bash
cp file.txt backup.txt
cp -r mydir/ backup/
```

---

## mv (Move)
- 파일 또는 디렉터리를 이동하거나 이름 변경

**예시**
```bash
mv oldname.txt newname.txt
mv file.txt /tmp/
```

---

## find
- 파일/디렉터리를 조건에 맞게 검색

**옵션**
- `-name`: 이름으로 검색  
- `-type`: 파일 타입 (f=파일, d=디렉터리)  
- `-size`: 크기 조건

**예시**
```bash
find . -name "*.log"
find /var -type d -name "log"
```

---

## rm (Remove)
- 파일 또는 디렉터리 삭제

**옵션**
- `-r`: 디렉터리 삭제  
- `-f`: 강제 삭제  
- `-i`: 삭제 확인

**예시**
```bash
rm file.txt
rm -rf myfolder/
```

---

## cat (Concatenate)
- 파일 내용 출력

**예시**
```bash
cat file.txt
```

---

## grep (Global Regular Expression Print)
- 패턴이 포함된 줄 검색

**옵션**
- `-i`: 대소문자 무시  
- `-r`: 디렉터리 내 검색  
- `-n`: 줄 번호 표시

**예시**
```bash
grep "error" logfile.txt
grep -rin "password" /etc
```

---

## 리다이렉션 (Redirection)

**종류**
- `>` : 출력 덮어쓰기  
- `>>`: 출력 추가  
- `<` : 입력으로 사용  
- `|` : 파이프 (출력을 다른 명령어의 입력으로 사용)

**예시**
```bash
echo "hello" > hello.txt
cat hello.txt | grep "he"
```

---

## less
- 긴 파일을 페이지 단위로 읽기

**예시**
```bash
less /var/log/syslog
```

---

## tar
- 압축 파일 생성 및 해제 (.tar, .tar.gz 등)

**옵션**
- `-c`: 생성  
- `-x`: 해제  
- `-z`: gzip 사용  
- `-v`: 진행 내용 출력  
- `-f`: 파일 지정

**예시**
```bash
tar -czvf archive.tar.gz folder/
tar -xzvf archive.tar.gz
```

---

## ifconfig
- 네트워크 인터페이스 설정 보기

**예시**
```bash
ifconfig
```

---

## chmod (Change Mode)
- 파일 권한 변경

**예시**
```bash
chmod 755 script.sh
chmod +x run.sh
```

---

## ps (Process Status)
- 현재 실행 중인 프로세스 목록

**옵션**
- `-e`: 모든 프로세스  
- `-f`: 전체 포맷  
- `aux`: 전체 사용자 프로세스 상세히

**예시**
```bash
ps aux | grep nginx
```

---

## kill
- 프로세스 종료

**예시**
```bash
kill 1234
kill -9 1234
```

---

## watch
- 명령어를 주기적으로 실행해 결과 모니터링

**예시**
```bash
watch -n 1 df -h
```

---

## export
- 환경 변수 설정

**예시**
```bash
export PATH=$PATH:/my/custom/bin
export EDITOR=vim
```

---

## alias
- 명령어에 별칭 지정

**예시**
```bash
alias ll='ls -alF'
alias grep='grep --color=auto'
```

### alias를 영구적으로 저장하기

```bash
echo $SHELL   # 현재 사용 중인 쉘 확인
vi ~/.bashrc  # bash 사용자
vi ~/.zshrc   # zsh 사용자
```

파일에 아래와 같은 alias를 추가한 후 저장:
```bash
alias ll='ls -alF'
```

변경사항 적용:
```bash
source ~/.bashrc
# 또는
source ~/.zshrc
```

---

## vi 편집기 사용법

**입력 모드 진입**
- `i`: 현재 위치에서 입력  
- `a`: 다음 문자 뒤에서 입력  
- `o`: 아래에 새 줄 추가

**명령 모드 (Esc를 눌러 진입)**
- `:w` : 저장  
- `:q` : 종료  
- `:wq`: 저장 후 종료  
- `:q!`: 저장하지 않고 종료  
- `dd` : 현재 줄 삭제  
- `yy` : 현재 줄 복사  
- `p`  : 붙여넣기  
- `/검색어` : 문자열 검색

**예시**
```bash
:wq   # 저장하고 종료
:q!   # 저장하지 않고 종료
```
