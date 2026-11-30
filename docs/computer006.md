# Computer-006 · GitHub 연결 확인

## 오늘 새로 쓴 명령
- 격리 작업 공간에서 `git remote add origin`, `git remote -v`, `git status`, `git log -1 --oneline`, `git check-ignore -v`, `git ls-files`를 실행했다.

## 찾아보고 알게 된 것
- `origin`은 원격 저장소 주소에 붙이는 별명이다. `git remote -v`에 fetch와 push 주소가 모두 `https://github.com/null210/security-agent-toolkit.git`로 표시됐고, 브라우저에서 해당 저장소의 공개 `main` 브랜치와 커밋을 확인했다.
- `.gitignore`가 `.env`, `.venv/`, `__pycache__/`에 적용되는지 `git check-ignore`로 테스트했다. `git ls-files -- .env .venv`에는 추적 경로가 없었다. 이미 추적 중인 파일은 `.gitignore`로 자동 해제되지 않는다.

## 막힌 것
- 격리 터미널에서 인터넷으로 `git fetch origin`을 실행할 수 없어 실제 GitHub 원격 추적 브랜치 설정은 확인하지 못했다. 사용자 PC의 VS Code 및 Git 설정도 건드리지 않았다.

## 다음에 확인할 것
- 사용자 PC에서 기존 변경 사항과 `origin` 주소를 확인한 뒤 `git fetch origin`, `git branch -vv`, `git status`로 `origin/main` 추적 상태를 확인한다.
