Welcome to the My-Wins-Portfolio wiki!

리눅스 기본 명령어 정리 

### pwd (Print Working Directory)
  - 현재 작업 중인 디렉터리의 전체 경로를 출력

### mkdir (Make Directory)
  - 새 디렉터리를 생성

-p: 부모 디렉터리까지 한 번에 생성

ex)
mkdir myfolder  
mkdir -p a/b/c  # 중간 디렉터리까지 생성

### ls (List)
   - 파일/디렉터리 목록 출력


-l: 상세 정보
-a: 숨김파일 포함
-h: 사람이 읽기 쉬운 크기
-R: 재귀적으로 하위 디렉터리까지

### cd (Change Directory)
  - 디렉터리 변경

### tree
  - 디렉터리 구조를 트리 형태로 출력

-L n: n 단계까지 출력
-a: 숨김파일 포함

ex)
tree -L 2


### cp (Copy)
  - 파일 또는 디렉터리 복사

-r: 디렉터리 복사
-i: 덮어쓰기 전 확인
-v: 복사 중 파일 표시

ex)
cp file.txt backup.txt
cp -r mydir/ backup/

### mv (Move)
 - 파일 또는 디렉터리를 이동하거나 이름 변경

ex)
mv oldname.txt newname.txt
mv file.txt /tmp/

### find
  - 파일/디렉터리를 조건에 맞게 검색

-name: 이름으로 검색
-type: 파일 타입 (f=파일, d=디렉터리)
-size: 크기 조건

ex)
find . -name "*.log"
find /var -type d -name "log"

### rm (Remove)
  - 파일 또는 디렉터리 삭제

-r: 디렉터리 삭제
-f: 강제 삭제
-i: 삭제 확인

ex)
rm file.txt
rm -rf myfolder/


### 시작: vi filename

i: 현재 위치에서 입력
a: 다음 문자 뒤에서 입력
Esc: 입력 모드 종료
:w: 저장
:q: 종료
:wq: 저장 후 종료
dd: 현재 줄 삭제
yy: 현재 줄 복사
p: 붙여넣기

/검색어: 검색

ex)
:wq  # 저장하고 종료
:q!  # 저장하지 않고 강제 종료


### cat (Concatenate)
  - 파일 내용 출력

ex)
cat file.txt

### grep (Global Regular Expression Print)
  - 패턴이 포함된 줄 검색

-i: 대소문자 무시
-r: 디렉터리 내 검색
-n: 줄 번호 표시

ex)
grep "error" logfile.txt
grep -rin "password" /etc

### 리다이렉션 (Redirection)

>: 출력 덮어쓰기
>>: 출력 추가
<: 입력으로 사용
|: 파이프 (출력을 다른 명령어 입력으로)

ex)
echo "hello" > hello.txt
cat hello.txt | grep "he"

### less
  - 긴 파일을 페이지 단위로 읽기

ex)
less /var/log/syslog

### tar
  - 압축 파일 생성 및 해제 (.tar, .tar.gz)

-c: 생성
-x: 해제
-z: gzip 사용
-v: 진행 내용 출력
-f: 파일 지정

ex)
tar -czvf archive.tar.gz folder/
tar -xzvf archive.tar.gz


### ifconfig
  - 네트워크 인터페이스 설정 보기 (IPv4 등)

### chmod (Change Mode)
  - 파일 권한 변경

ex)
chmod 755 script.sh
chmod +x run.sh  # 실행 권한 추가

### ps (Process Status)
  - 현재 실행 중인 프로세스 목록

-e: 모든 프로세스
-f: 전체 포맷
aux: 전체 사용자 프로세스 상세히

ex)
ps aux | grep nginx

### kill
  - 프로세스 종료


kill 1234
kill -9 1234  # 강제 종료

### watch
  - 명령어를 주기적으로 실행해 결과 모니터링

watch -n 1 df -h  # 1초마다 디스크 용량 확인

### export
  - 환경 변수 설정

ex)
export PATH=$PATH:/my/custom/bin
export EDITOR=vim

### alias
  - 명령어에 별칭 지정

ex)
alias ll='ls -alF'
alias grep='grep --color=auto'

+ 
echo $SHELL
vi ~/.bashrc
해당파일에 alias 명령어를 입력하고 저장하면 터미널 종료 후에도 저장됨




