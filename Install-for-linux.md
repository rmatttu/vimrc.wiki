# CentOS7にlua付きvimをインストールする

CentOS-7-x86_64-Minimal-1511.iso を使用して仮想マシン上で動作確認した

※下記はroot権限を持つユーザで実行すること

# vim をアンインストール

	# yum remove vim-enhanced
 	or
	# yum remove vim



# 各種ツールインストール

## perl-ExtUtils-Embedをインストール
	
	# yum -y install perl-ExtUtils-Embed


## luaインストール

	# yum -y install mercurial ncurses-devel lua lua-devel

# ソース取得とコンパイル

## vimのソースを取得

	# cd /usr/local/src
	# yum -y install wget
	# wget ftp://ftp.vim.org/pub/vim/unix/vim-8.0.tar.bz2


## 取得したソースの解凍

	# yum -y install bzip2
	# tar xvf vim-8.0.tar.bz2


## vimのコンパイル

	# yum -y install perl
	# yum -y install gcc
	# cd vim80
	# ./configure  --enable-multibyte  --with-features=huge  --enable-luainterp  --enable-perlinterp  --enable-pythoninterp  --with-python-config-dir=/usr/lib64/python2.6/config  --enable-rubyinterp  --with-ruby-command=/usr/bin/ruby 
	# make


# インストールと確認

## コンパイルしたvimのインストール

	# make install

luaが入ってること確認

	# vim --version


> ...
> +cursorshape     +localmap        +reltime         +wildmenu
> +dialog_con      +lua             +rightleft       +windows
> +diff            +menu            -ruby            +writebackup
> ....

luaが+になっていたら正常に完了

