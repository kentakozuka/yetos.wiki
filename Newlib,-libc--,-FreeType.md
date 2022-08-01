- 標準Cライブラリ
- OSが入っていない組み込み機器などでも簡単に使えるように移植性が高い作りになっている。
- YetOSではカーネル、アプリの両方で使用するため、各ディレクトリに `newlib_support.c`を用意する


YetOSでは標準ライブラリはビルド済の以下を使用。

- [Newlib](https://sourceware.org/newlib/)
- [libc++](https://libcxx.llvm.org/)
- [FreeType](https://www.freetype.org/)


詳しくは[ここ](https://github.com/uchan-nos/mikanos-build/tree/master/devenv_src/stdlib)を参照