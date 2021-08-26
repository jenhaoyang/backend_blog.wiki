1. 到有git版控的專案資料夾
2. 製作一個檔案.git/hooks/pre-commit 包含以下內容
```bash
#!/bin/sh

branch="$(git rev-parse --abbrev-ref HEAD)"

if [ "$branch" = "master" ]; then
  echo "You can't commit directly to master branch"
  exit 1
fi
```
3.讓檔案設為可執行
```
$ chmod +x .git/hooks/pre-commit
```

參考:  
https://stackoverflow.com/a/40465455  