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


## sk1418/HowMuch

```
" ---------------------------------------------------------------------------
" sk1418/HowMuch
"
" nnoremap <Leader>? <S-v><Space>?=<Esc><Esc>
" nnoremap <Leader>a <S-v><Leader>
```