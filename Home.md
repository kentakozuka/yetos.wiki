Welcome to the yetos wiki!

## メモ


macOS上でビルドしてみる

「ゼロからのOS自作入門」の副読本的記事

https://www.xquartz.org/

binary fileとCのhello worldできた

QEMU, XQuartzとかブラックボックスすぎるな。。。
okbook見てみるか

## BIOS

- Basic Input/Output System
- マザーボードの ROM に組み込まれているプログラム

```mermaid
graph TB;
  OS---Loader
  Loader---BIOS
  BIOS---Firmware
  Firmware---Hardware
```

- Legacy BIOS
- UEFI BIOS

### Legacy BIOS

- 昔のBIOS

### UEFI

- Unified Extensible Firmware Interface
- OSとファームウェア間のインタフェースの仕様
- UEFI ブートマネージャが FAT ファイルシステムでフォーマットされた EFI System Partition (ESP) に存在する UEFI アプリケーション (この場合特に UEFI OS ローダ) を実行する

```sh
Number  Start   End     Size    File system  Name                   Flags
 1      1049kB  274MB   273MB   fat32        EFI system partition   boot, esp
```

### QEMU

- エミュレータ
- あるマシン用に作られた OS やプログラムを他のマシンで動かすことができます。

### X Window System (X11, X)

- ビットマップディスプレイ上でウィンドウシステムを提供する表示プロトコル
- リファレンス実装として X.Org Server があり、多くのUnix系OSで採用されている。
- macOSの実装は XQuartz (X11.app)

### ファイル形式

- PE
Windows標準。拡張子は`.exe`。

- ELF
Linux標準。

- COFF
オブジェクトファイル形式。PEファイルを作成する過程の中間ファイルとして使われることが多い。COFFのオブジェクトファイルをリンクしてPEファイルを作る、という流れが一般的。

### リンカ

- 機械語のプログラムの断片を適切に結合し、実行可能なプログラムとして生成するためのプログラム
- C言語を例にとると、ソースコードがコンパイルされるとオブジェクトファイルというプログラムの断片が生成します。これらのオブジェクトファイルやライブラリを適切に組み合わせることで、ライブラリや実行可能プログラム(exeファイル)を作製します。

### UEFI


### EDK2

[Github repo](https://github.com/tianocore/edk2)

- UEFIの開発キット。
- UEFI BIOS自体とUEFI BIOS上で動くアプリの両方の開発に使用できる
