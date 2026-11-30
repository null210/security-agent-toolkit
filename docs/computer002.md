# Computer-002 · 폴더 만들기와 이동

## 오늘 새로 쓴 명령
- PowerShell에서 `Get-Location`, `New-Item -ItemType Directory`, `cd docs`, `cd ..`를 실행했다.
- 작업 공간에 `security-agent-toolkit/agent_core`와 `security-agent-toolkit/docs`를 만들었다. `docs`에서 `cd ../agent_core`로 옆 폴더에 이동한 뒤 `cd ..`로 상위 폴더에 돌아오는 것도 확인했다.

## 찾아보고 알게 된 것
- 절대경로는 파일 시스템의 시작점부터 쓴 주소이고, 상대경로는 현재 폴더를 기준으로 쓴 주소다.
- `.`은 현재 폴더, `..`는 바로 위 폴더다. `cd ..`는 현재 위치에서 한 단계 위로 이동하고, Git Bash의 `cd ~`는 홈 폴더로 이동한다.

## 막힌 것
- 작업 환경에서 Git Bash가 실행되지 않아 PowerShell로 같은 폴더 이동을 검증했다. 이 작업 공간에는 기존 `computer001.md`가 없어서 함께 옮기지 못했다.

## 다음에 확인할 것
- 내 PC의 Git Bash에서 `pwd`, `cd ~`, `ls security-agent-toolkit/docs`로 실제 홈 경로와 `computer001.md`, `computer002.md`를 확인한다.
- 폴더 이름에 공백이 있으면 `cd "My Documents"`처럼 따옴표로 감싼다.
