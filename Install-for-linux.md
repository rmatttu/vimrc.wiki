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
	# wget ftp://ftp.vim.org/pub/vim/unix/vim-7.4.tar.bz2


## 取得したソースの解凍

	# yum -y install bzip2
	# tar xvf vim-7.4.tar.bz2


## vimのコンパイル

	# yum -y install perl
	# yum -y install gcc
	# cd vim74
	# ./configure  --enable-multibyte  --with-features=huge  --enable-luainterp  --enable-perlinterp  --enable-pythoninterp  --with-python-config-dir=/usr/lib64/python2.6/config  --enable-rubyinterp  --with-ruby-command=/usr/bin/ruby 
	# make


### ここで下記のようなビルドエラーが出る場合、

> /usr/bin/perl -e 'unless ( $] >= 5.005 ) { for (qw(na defgv errgv)) { print "#define PL_$_ $_\n" }}' > auto/if_perl.c

> /usr/bin/perl /usr/share/perl5/ExtUtils/xsubpp -prototypes -typemap \

> 	/usr/share/perl5/ExtUtils/typemap if_perl.xs >> auto/if_perl.c

> Can't open perl script "/usr/share/perl5/ExtUtils/xsubpp": そのようなファイルやディレクトリはありません

> make[1]: *** [auto/if_perl.c] エラー 2

> make[1]: ディレクトリ `/usr/local/src/vim74/src' から出ます

> make: *** [first] エラー 2

「[vimをソースからビルド - Qiita](http://qiita.com/hidetzu/items/b19b0f324b4eea9364fe)」のリンクを参照しsrc/Makefileを編集してみる

/usr/local/src/vim74/src/Makefile 2454行目

	 $(PERL) $(PERLLIB)/ExtUtils/xsubpp -prototypes -typemap \
	 
を

	$(PERL) $(PERLLIB)/vendor_perl/ExtUtils/xsubpp -prototypes -typemap \

に変更
	
※先頭にはwhitespaceではなくちゃんとtabを入れてね



### コンパイルしなおしてみる

	# make clean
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

