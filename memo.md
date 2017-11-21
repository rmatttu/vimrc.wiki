# memo


## dein update?

bat file for windows 

```bat

cd %userprofile%\.vim\dein.vim\repos\github.com

for /D %%A in (*) do (
    for /D %%B in (%%A/*) do (
        echo %%A\%%B
        cd %%A\%%B
        git reset --hard
        git pull
        cd ../../
    )
)
pause
```


## installation for ubuntu

```bash
apt-get update
apt-get -y install vim-gtk
```


## backup settings


```vim
" .swapファイル
" set noswapfile
set directory=~/.vim/tmp

" バックアップファイル
set backupdir=~/.vim/tmp
" set nowritebackup
" set nobackup

" undo ファイルを作成しない
set noundofile
```
