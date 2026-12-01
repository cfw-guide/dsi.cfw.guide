# SDカードのセットアップ

このページは、お持ちの機器用にSDカードの準備をするためのものです。 この操作でSDカードをフォーマットし、エラーがないかの確認をします。このセクションでは、SDアソシエーションの仕様に合わせてSDカードをフォーマットします。 Homebrewアプリの実行において発生しうる多くの問題を修正できるでしょう。

::: danger

追加されたデバイス名をメモしてください。 上記の例では`mmcblk0p1`ですこの手順を進める前に必ずSDカードの内容をバックアップしてください。 処理によってカード内のデータは完全に失われます。

:::

::::::::: tabs

:::::::: tab default Windows

### Section I - Formatting your SD card

::: warning

Windows標準のフォーマット機能を使用することは推奨されません。この機能では、SDアソシエーションが定める適切な仕様に従ってSDカードをフォーマットできないため、自作ソフトとの間で互換性の問題が生じる可能性があるからです。

:::

Choose one formatting method, then continue to Section II to check your card for errors.

::::::: tabs id="windows-formatter"

:::::: tab default sdFormatWindows

#### セクション I - sdFormatWindowsを使用したSDカードのフォーマット

::: tip

ウイルス対策ソフトウェアは、このアプリケーションをウイルスとして検出する可能性があります。しかしそれは誤検知です。アプリケーションは安全にご利用いただけます。

:::

1. [sdFormatWindows](https://github.com/flashcarts/sdFormatWindows/releases/latest/download/sdFormatWindows.exe)の最新版をダウンロードしてください
2. ダウンロードした場所から `sdFormatWindows` アプリケーション（.exeファイル）を実行してください。実行には管理者権限が必要です
3. SDカードドライブを選択してください
   - SDカードが**32GB以下**の場合は、デフォルト設定を使用できます
   - SDカードが**64GB以上**の場合は、"**Format as FAT32**"と "**Force 32KiB Cluster Size**"オプションを有効にしてください
4. `フォーマット`を押してフォーマット作業を開始します

::::::

:::::: tab SD Memory Card Formatter + GUIFormat

#### Section I (Alternative) - SD Memory Card Formatter and GUIFormat

::: warning

Make sure to use the correct tab for your SD card size. This is important, or you may end up formatting to the wrong filesystem by choosing the wrong tab!

:::

::::: tabs id="windows-card-size"

:::: tab default 32GB or less

1. Download the latest version of [SD Memory Card Formatter](https://www.sdcard.org/downloads/formatter/sd-memory-card-formatter-for-windows-download/).
2. Insert your SD card into your computer.
3. Run `SD Card Formatter Setup` (the `.exe` file) in the downloaded `.zip` file with Administrator privileges, then install the program.
4. Run `SD Card Formatter` from the Start Menu.
5. Select your SD card’s drive letter for `Select Card`.
   - Make sure you choose the correct drive letter, otherwise you might accidentally erase the wrong drive!
6. Ensure that `Quick Format` is selected.
7. Click `Format`.
8. Click `OK`.
9. Wait for the format to finish.
10. Click `OK`.
11. Close the SD Card Formatter program.

::::

:::: tab 64GB or larger

1. Download the latest version of [SD Memory Card Formatter](https://www.sdcard.org/downloads/formatter/sd-memory-card-formatter-for-windows-download/).
2. Insert your SD card into your computer.
3. Run `SD Card Formatter Setup` (the `.exe` file) in the downloaded `.zip` file with Administrator privileges, then install the program.
4. Run `SD Card Formatter` from the Start Menu.
5. Select your SD card’s drive letter for `Select card`.
   - Make sure you choose the correct drive letter, otherwise you might accidentally erase the wrong drive!
6. Ensure that `Quick Format` is selected.
7. Click `Format`.
8. Click `OK`.
9. Wait for the format to finish.
10. Click `OK`.
11. Close the SD Card Formatter program.

:::warning Note

**You're not done yet!** Your SD card will be formatted to exFAT at this point. The following steps will format it to FAT32.

:::

12. Download [GUIFormat.](https://ridgecrop.co.uk/guiformat.htm)
13. Run `guiformat.exe`.
14. Select your SD card’s drive letter for `Drive`.
    - Make sure you choose the correct drive letter, otherwise you might accidentally erase the wrong drive!
15. Set `Allocation unit size` to `32768`.
16. Ensure that `Quick Format` is selected.
17. Click `Start`.
18. Click `OK`.

:::info Errors in GUIFormat

You may encounter an error while using GUIFormat. See below for possible codes and solutions:

**Failed to open device: GetLastError()=32**

- Close everything that may be using the SD card, such as any File Explorer windows.

**GetLastError()=1117**

- Your SD card write-protection switch may be enabled. The lock switch must be flipped upwards to allow writing to the SD card. (including formatting)

:::

19. Wait for the format to finish.
20. Click `Close`.

::::

:::::

::::::

:::::::

### セクション II - SDカードの読み書きエラーの確認

1. [H2testwのアーカイブ](http://www.heise.de/ct/Redaktion/bo/downloads/h2testw_1.4.zip)をダウンロード・展開します
   - 上のリンクが切れているときは、[archive.orgから](https://web.archive.org/web/20210912045431/http://www.heise.de/ct/Redaktion/bo/downloads/h2testw_1.4.zip)ダウンロードしてください
   - チェックを行うSDカード以外の、任意の外付けメディアに展開することも可能です
2. SDカードをコンピュータに挿入した状態で`h2testw.exe`を実行します
3. H2testwで表示する言語を選択します
4. `Select target`でお使いのSDカードを選択します
5. 忘れずに`all available space`を選択します
6. 「Write + Verify」をクリックしてください(このオプションがグレーアウトしている場合は、セクションIの手順に従ってSDカードがフォーマットされていることを確認してください)

- 処理が完了するまで待ちます。 下記は出力の例です：

::: tip

テスト結果が`Test finished without errors`であればお持ちのSDカードは正常です。SDカード上の`.h2w`ファイルはすべて削除して構いません。

:::

::: danger

異なる結果が表示されていれば、お持ちのSDカードは破損・損傷している恐れがあり、新しいSDカードに交換が必要です！

:::

::::::::

:::::::: tab Linux

::: tip

このセクションでは、SDアソシエーションの仕様に合わせてSDカードをフォーマットします。 Homebrewアプリの実行において発生しうる多くの問題を修正できるでしょう。

:::

::: danger

このセクションでは、SDアソシエーションの仕様に合わせてSDカードをフォーマットします。 Homebrewアプリの実行において発生しうる多くの問題を修正できるでしょう。この操作では、64GB以上のSDカードは`exFAT`でフォーマットされます。 You _must_ follow both Sections I & II to re-format to `FAT32`.

:::

### セクション I - sdFormatLinuxを使用したSDカードのフォーマット

1. SDカードがLinuxマシンに挿入されて**いない**ことを確認します
2. [sdFormatLinux](https://github.com/profi200/sdFormatLinux/releases/download/v0.2.0/sdFormatLinux_v0.2.0.7z)の最新バージョンをダウンロードし、解凍してください
3. Linuxのターミナルを起動します
4. `watch "lsblk"`を打ちます
5. SDカードをLinuxマシンに挿入します
6. 出力を見ます。以下のように映るはずです：

```
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
mmcblk0     179:0    0   3,8G  0 disk
└─mmcblk0p1 179:1    0   3,7G  0 part /run/media/user/FFFF-FFFF
```

1. 追加されたデバイス名をメモしてください。上記の例では、それは `mmcblk0` でした
   - `RO`が1になっていたら、ロックスイッチが下にスライドしないようにしてください
   - パーティション`mmcblk0p1`ではなく、デバイス`mmcblk0`を対象にしていることを確認してください
2. Ctrl + C を押してメニューを終了します
3. sdFormatLinuxを展開した場所へ移動してください
4. `sudo ./sdFormatLinux -f -e trim /dev/(前述のデバイス名)`を実行してSDカードをフォーマットしてください

::: tip

「Error: Device is mounted」というエラーメッセージが表示された場合は、上記のステップを完了させるために、`sudo umount /dev/(前述のパーティション名)` を実行する必要があります。

:::

### セクション II - mkdosfsでフォーマット

このセクションでは、64GB 以上の SD カードを FAT32 にフォーマットします。

::: tip

SDカードの容量が32GB以下の場合は、ここを飛ばしてセクション III に進んでください。

:::

1. SDカードがLinuxマシンに挿入されて**いない**ことを確認します
2. Linuxのターミナルを起動します
3. `watch "lsblk"`を打ちます
4. SDカードをLinuxマシンに挿入します
5. 出力を見ます。以下のように映るはずです：

```
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
mmcblk0     179:0    0   3,8G  0 disk
└─mmcblk0p1 179:1    0   3,7G  0 part /run/media/user/FFFF-FFFF
```

1. デバイスのパーティション名をメモしてください。上記の例では`mmcblk0p1`です
   - `RO`が1になっていたら、ロックスイッチが下にスライドしないようにしてください
   - `mmcblk0` ではなく `mmcblk0p1` という**デバイス**をターゲットにしていることを確認してください
2. Ctrl + C を押してメニューを終了します
3. SDカードをFAT32形式でフォーマットために、`sudo mkdosfs /dev/(前述のパーティション名) -s 64 -F 32` を実行してください

### セクション III - F3の使用

1. [F3のアーカイブ](https://github.com/AltraMayor/f3/archive/v10.0.zip)をダウンロード・展開してください。
2. F3のディレクトリでターミナルを起動します
3. `make`を実行してF3をコンパイルします
4. `cd build` を実行して、F3 がコンパイルされた `build` ディレクトリに移動します
5. SDカードを挿入してマウントしたら、`./f3write <your sd card mount point>`を実行します
   - 処理が完了するまで待ちます。 下記は出力の例です：下記は出力の例です：
   ```
   $ ./f3write /media/michel/6135-3363/
   Free space: 29.71 GB
   Creating file 1.h2w ... OK!
   ...
   Creating file 30.h2w ... OK!
   Free space: 0.00 Byte
   Average Writing speed: 4.90 MB/s
   ```
6. `./f3read <your sd card mount point>`を実行します

- 処理が完了するまで待ちます。 下記は出力の例です：下記は出力の例です：
  ```
  $ ./f3read /media/michel/6135-3363/
                    SECTORS      ok/corrupted/changed/overwritten
  Validating file 1.h2w ... 2097152/        0/      0/      0
  ...
  Validating file 30.h2w ... 1491904/        0/      0/      0

     Data OK: 29.71 GB (62309312 sectors)
  Data LOST: 0.00 Byte (0 sectors)
              Corrupted: 0.00 Byte (0 sectors)
     Slightly changed: 0.00 Byte (0 sectors)
           Overwritten: 0.00 Byte (0 sectors)
  Average Reading speed: 9.42 MB/s
  ```

___

::: tip

テスト結果が`Data LOST: 0.00 Byte (0 sectors)`であればお持ちのSDカードは正常です。SDカード上の`.h2w`ファイルはすべて削除して構いません。

:::

::: danger

異なる結果が表示されていれば、お持ちのSDカードは破損・損傷している恐れがあり、新しいSDカードに交換が必要です！

:::

::::::::

:::::::: tab macOS

### セクション I - SDメモリカードフォーマッターでフォーマット

::: tip

このセクションでは、SDアソシエーションの仕様に合わせてSDカードをフォーマットします。 Homebrewアプリの実行において発生しうる多くの問題を修正できるでしょう。

:::

::: danger

このセクションでは、SDアソシエーションの仕様に合わせてSDカードをフォーマットします。 Homebrewアプリの実行において発生しうる多くの問題を修正できるでしょう。出力を見ます。 以下のように映るはずです：

:::

1. [SDメモリカードフォーマッター](https://www.sdcard.org/ja/downloads-2/formatter-2/)の最新版をダウンロードします
   - エンドユーザーライセンス契約に同意してダウンロードを始めてください
2. ダウンロードした`.zip`ファイルに含まれる`Install SD Card Formatter`(`.mpkg`ファイル)を実行します
3. `SDカードフォーマッタ`を実行します
4. SDカードを選択します
5. `クイックフォーマット`が選択されていることを確認します
6. フォーマットを開始します

### セクション II - ディスクユーティリティでフォーマット

このセクションでは、32GBより大きいSDカードをFAT32でフォーマットします。

::: tip

SDカードの容量が32GB以下の場合は、ここを飛ばしてセクション III に進んでください。

:::

#### OS X El Capitan (10.11) 以降

1. ディスクユーティリティアプリケーションを起動します
2. 左上の`表示`パネルで`すべてのデバイスを表示`を選択します
3. サイドバーからSDカードを選択します
   - SDカードが正しく選択されていることを確認してください。さもないと、意図しないドライブを消してしまう可能性があります！
4. 上部にある`消去`をクリックします
5. `フォーマット`を`MS-DOS (FAT32)`に設定します
   - El Capitan(10.11)〜Catalina(10.15)では`MS-DOS (FAT)`を選択してください。
6. `方式`を`マスター・ブート・レコード`に設定します
   - `方式`が表示されない場合、`キャンセル`をクリックし、ボリュームではなくデバイスを選択してください
7. `消去`をクリックし、`完了`をクリックします

#### OS X Yosemite (10.10) 以前

1. ディスクユーティリティアプリケーションを起動します
2. サイドバーからSDカードを選択します
   - SDカードが正しく選択されていることを確認してください。さもないと、意図しないドライブを消してしまう可能性があります！
3. 上部にある`パーティション作成`をクリックします
   - `パーティション作成`が表示されない場合、ボリュームではなくデバイスを選択してください
4. `パーティションのレイアウト：`を`1 パーティション`に設定します
5. `フォーマット`を`MS-DOS (FAT)`に設定します
6. オプションボタン(パーティション テーブルの下)から、`マスター・ブート・レコード`を選択します
7. `OK` -> `適用` -> `パーティション`とクリックしていきます

### セクション III - F3の使用

1. ターミナルを開きます
2. `brew install f3`を実行して、brewからF3をインストールします
   - brewを持っていない場合は、[brew.sh](https://brew.sh)の指示に従ってインストールしてください
3. SDカードを挿入してマウントしたら、`f3write <your sd card mount point>`を実行します
   - 処理が完了するまで待ちます。 下記は出力の例です：下記は出力の例です：
   ```
   $ f3write /Volumes/SD\ CARD
   Free space: 29.71 GB
   Creating file 1.h2w ... OK!
   ...
   Creating file 30.h2w ... OK!
   Free space: 0.00 Byte
   Average Writing speed: 4.90 MB/s
   ```
4. `f3read <your sd card mount point>`を実行します
   - 処理が完了するまで待ちます。 下記は出力の例です：下記は出力の例です：
   ```
   $ f3read /Volumes/SD\ CARD
                     SECTORS      ok/corrupted/changed/overwritten
   Validating file 1.h2w ... 2097152/        0/      0/      0
   ...
   Validating file 30.h2w ... 1491904/        0/      0/      0

      Data OK: 29.71 GB (62309312 sectors)
   Data LOST: 0.00 Byte (0 sectors)
               Corrupted: 0.00 Byte (0 sectors)
      Slightly changed: 0.00 Byte (0 sectors)
            Overwritten: 0.00 Byte (0 sectors)
   Average Reading speed: 9.42 MB/s
   ```

___

::: tip

テスト結果が`Data LOST: 0.00 Byte (0 sectors)`であればお持ちのSDカードは正常です。SDカード上の`.h2w`ファイルはすべて削除して構いません。

:::

::: danger

異なる結果が表示されていれば、お持ちのSDカードは破損・損傷している恐れがあり、新しいSDカードに交換が必要です！

:::

::::::::

:::::::::

::: tip

もうSDカードの内容を復元して、次に進んでOKです。

:::

