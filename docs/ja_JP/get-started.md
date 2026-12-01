# はじめる

エクスプロイトの準備として、まずはHomebrewツールをダウンロードすることから始めます。

## 必要事項

- ダウンロードしたファイルをSDカードへコピーする手段
- [7-Zip](https://www.7-zip.org/) (Windows), [The Unarchiver](https://apps.apple.com/us/app/the-unarchiver/id425424353) (macOS), または [ZArchiver](https://play.google.com/store/apps/details?id=ru.zdevs.zarchiver) (Chromebook) などのZipファイルを解凍できるアプリケーション
  - WinRARの使用はお勧めしません。ファイルが壊れる恐れがあるためです。
  - Windows 11を使用している場合は、ファイル名が長すぎるか無効であるというエラーが発生するため、Windows標準の解凍機能を使用しないことをお勧めします
- 品質の良い有名ブランドのSDカード(または、SDアダプター付きの有名ブランド製microSDカード)。**非正規ブランド品や偽造品のSDカードを使用すると、互換性の問題が生じたり、データが失われたりする可能性があるため、注意が必要です！** 偽造microSDカードに関する詳細については、[こちらの記事](https://www.flashcarts.net/microsd-fakes)をご覧ください。なお、ここに記載されている情報は、標準サイズのSDカードにも当てはまります。
  - **Not all SD card brands are compatible with the DSi** and will cause strange issues and homebrew & games may not work properly on them so please ensure you get a brand that is not listed as incompatible. The list of incompatible SD cards is [listed on this page.](https://www.flashcarts.net/microsd-compatibility)

## セクション I - 準備

::: warning

SDカードが[このガイド](sd-card-setup.html)に従って正しくフォーマットされているか確認してください。この手順をスキップすると、自作ソフトとの互換性の問題が生じたり、ファイルシステムが適切でないSDカードを使用することになったりする可能性があります。

:::

1. SDカードをPCに挿入します
2. 最新の [dumpTool](https://dsi.cfw.guide/assets/files/dumptool/boot.nds) を`boot.nds`としてダウンロードしてください
3. `boot.nds`ファイルをSDカードのルートにコピーします
   - `boot (1).nds` または他の名前の代わりに `boot.nds` という名前であることを確認してください

::: tip

SDカードの「ルート」が何だか分からないって？[この画像を見てください](/assets/images/sdroot/en_US.png)

:::

## セクション II - Unlaunchがインストール済みか確認する

Unlaunch は DSi コンソール自体にインストールされるブートコードエクスプロイトで、起動時にコンソールを完全に制御できます。 その結果、DSiシステムアプリやDSiWareタイトルからの制限を受けず、Homebrewアプリがハードウェアにフルアクセスできるようになります。

中古品の一部のDSiコンソールには、既にUnlaunchがインストールされている可能性があります。

確認するには、 <kbd class="face">A</kbd> + <kbd class="face">B</kbd> ボタンを押しながら<kbd class="face">POWER</kbd> ボタンを押してください。

- 上部の画面に`Nocash Unlaunch.dsi`と表示されるメニューが表示された場合は、Unlaunch がすでにインストールされていることを意味し、[NANDのバックアップ](dumping-nand.html) を続行できます。
- DSi メニューが表示された状態で正常に起動する場合は、セクションIIIに進みます。

## セクション III - Memory Pit

Memory PitはDSiカメラを利用したエクスプロイトで、すべてのファームウェアバージョンに対応しています。

Unlaunchをインストールせずにエクスプロイトを使用すると、一部のHomebrewとの互換性が制限される可能性があります。 DSiのHomebrewやDSi強化対応ゲームのカメラ機能に問題が生じた場合は、このガイドに戻って、代わりに[他のエクスプロイト](alternate-exploits.html) を試すことができます。

::: tip

[エクスプロイトの起動](launching-the-exploit.html)に進む

:::
