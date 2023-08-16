포크와 동기화할 새 원격 업스트림 리포지토리를 지정
```
$ git remote add upstream URL_OF_ORIGINAL_REPO
```
업스트림 리파지토리에 변경 사항 가져오기
```
$ git fetch upstream
```
```
$ git checkout main
$ git merge upstream/master
```
체크아웃 하고나서 병합
```
$ git add .
$ git commit -m "Resolved merge conflicts"
$ git push origin main
```