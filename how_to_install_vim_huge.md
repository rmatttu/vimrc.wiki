# CentOSにHuge版Vimをインストール


viコマンドはvimのエイリアス

下記コマンドで確認できる

```bash
$ vi --version

VIM - Vi IMproved 7.4 (2013 Aug 10, compiled Dec 21 2016 17:00:35)
Included patches: 1-160
Modified by <bugzilla@redhat.com>
Compiled by <bugzilla@redhat.com>
Small version without GUI.  Features included (+) or not (-):
....
```


機能最小版がインストールされていた


機能強化版をインストール


```bash
$ sudo yum -y install vim-enhanced
$ vim --version

VIM - Vi IMproved 7.4 (2013 Aug 10, compiled Dec 21 2016 17:00:20)
適用済パッチ: 1-160
Modified by <bugzilla@redhat.com>
Compiled by <bugzilla@redhat.com>
Huge 版 without GUI.  機能の一覧 有効(+)/無効(-)
...
```


Huge版がインストールされた

vim の設定ファイルを作成
（vimの設定を適用したいユーザにあらかじめログインしておく）


```bash
$ cd ~
$ cat > .vimrc <<-EOC
" オートインデント設定等
set autoindent
set smartindent

" 検索設定
set ignorecase
set smartcase

" 行番号
set number

" ワードラップ
set nowrap

set noshowmode
set autoread

" ステータスバー2行
set laststatus=2

" シンタックスハイライト
syntax on
autocmd QuickFixCmdPost *grep* cwindow

" Unix 用設定
if has('unix')
    " BSで削除できるものを指定する
    set backspace=indent,eol,start
    " vimの表示履歴等保存設定
    " テスト中
    set viminfo='100,<50,s10,h,rA:,rB:
endif


" ---------------------------------------------------------------------------
" KeyMap

" Esc2回で検索時のハイライトを消す
noremap <ESC><ESC> :noh<ENTER>
" タブ切り替えをgwで行う
nnoremap gw <C-w><C-w>

nmap <Space> <Leader>
vmap <Space> <Leader>



" ---------------------------------------------------------------------------
" Color
set runtimepath+=~/.vim/repo/vim-desert256
colorscheme desert256



EOC
```


カラースキーム「desert256」をインストール
githubに上がっているものを使用する


```bash
$ mkdir -p .vim/repo/
$ cd .vim/repo
$ git clone https://github.com/brafales/vim-desert256.git
```


vim軽量版をアンインストールしてしまうと、依存関係によりsudoもアンインストールされてしまう


しかたがないのでエイリアスを設定する


```bash
alias vi="vim"
```


以上



