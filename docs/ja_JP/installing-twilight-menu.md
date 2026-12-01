# TWiLight Menu++のインストール

1. 最新の [`TWiLightMenu-DSi.7z`](https://github.com/DS-Homebrew/TWiLightMenu/releases/latest/download/TWiLightMenu-DSi.7z) をダウンロード
   - ダウンロードがスタートしない場合は、[リリース ページ](https://github.com/DS-Homebrew/TWiLightMenu/releases/latest)を参照し、`Assets`までスクロールしてファイルをダウンロードしてください
2. `TWiLightMenu-DSi.7z`を解凍
   - Windowsをお使いの場合は、`TWiLightMenu-DSi.7z` を右クリックし、「その他のオプションを確認」（Windows 11の場合）を選択して、「7-zip」にカーソルを合わせ、「すべて展開」をクリックしてください
3. Unlaunchがインストールされていない場合は、SDカードのルートから`boot.nds`を削除してください
4. TWiLightMenu-DSiのファイル内から、次のファイル/フォルダをSDカードのルートにコピーしてください:
   - `_nds`
   - `BOOT.NDS`
   - `roms`
   - hiyaCFWがインストールされている場合は、`title`フォルダをSDカードのルートにコピーしてください

::: warning

If you get an error thats says **"The filename you've specified is either invalid or too long. Specify a different filename"**, this means you are using the built in Windows Extractor and you must use a compatible extractor such as [7-zip](https://7-zip.org/) as specified in the [getting started](get-started.html) section.

:::

::: tip

DS(i) と GBA より前のコンソールのゲームをプレイしたい場合、および他の追加機能 (アドオンのこと) を使用したい場合は、[アドオンのインストール](https://wiki.ds-homebrew.com/twilightmenu/installing-addons?tab=manual) を参照してください。

:::

### インストール後

dumpTool の起動に[使用したエクスプロイト](launching-the-exploit.html)を実行すると、TWiLight Menu++ が起動します。まず、言語と地域を選択するように求められます。本体の言語やリージョンに一致させる必要はないので、好きなものを選んでください。

::: tip

[Unlaunchのインストール](installing-unlaunch.html)に進む(任意)

:::
