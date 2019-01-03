This area is about code contribution

## GIT settings
After checkout please configure (local):
```
git config branch.autosetuprebase always
git config branch.master.rebase true
git config core.autocrlf input
git config color.ui auto
git config push.default simple
git config --add remote.origin.fetch +refs/tags/*:refs/tags/*
```