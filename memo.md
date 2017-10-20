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

