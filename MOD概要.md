## 使用上の注意

* 本MODを使用したことによって生じた一切の損害に対して本MOD製作者は一切の責任を負いません。
* 本MODはベータ版です。ゲームが強制終了する等の不具合が残っている可能性があります。
* Lua.asiを導入していると本MODが上手く動作しないとの報告があります。他MODとの干渉についてはサポートしません。
* **InfernoMODを使用した動画をニコニコ動画に投稿する場合は、[GTAVインフェルノMODロゴ](http://seiga.nicovideo.jp/seiga/im5344378)をコンテンツツリーの親として登録してください**

## ダウンロード

**上記の利用上の注意をよく読んだ上でダウンロードしてください**  
[ダウンロード](https://github.com/TORISOUP/GTAV_InfernoScripts/releases)

各バージョンの下の方にある`Assets`からzipファイルとしてダウンロードできます。

![image](https://github.com/user-attachments/assets/ead7eaef-8604-40e8-a165-9ab068bb3d1f)


## 導入方法

1. [Script Hook V .NET nightly](https://github.com/scripthookvdotnet/scripthookvdotnet-nightly/releases)をGTAVに導入してください。
2. 本MODをDL後、zipファイルを解凍し同梱のscriptsディレクトリをそのままGTA5.exeと同じディレクトリにコピーしてください。

`\Grand Theft Auto V\Scripts\Inferno.dll` みたいなディレクトリ構成が正しいです

## 使い方

### メニュー

デフォルトの設定では「**F5**」キーを入力することで操作メニューが開きます。キーボードのカーソルキーで操作、Enterで決定、バックスペースで戻るです。

このメニューより各種機能の起動や設定の変更ができます。

![image](https://github.com/user-attachments/assets/33919360-6e89-4211-8e9e-8e541655407b)
![image](https://github.com/user-attachments/assets/ea5f39e7-512c-46ed-b3b9-74585fa2ac68)


### ショートカットコマンド

各MODにはショートカットキーが登録されており、ゲーム中に直接キーボード入力することでON/OFFを切り替えることができます。
また「allon」と入力した場合は設定したすべてのMODを一斉にONにすることができます。

### MODをOFFにする場合

OFFにする場合はSciprtHookVDotNet側でスクリプトのリロードを実行してください。
事前に`ScriptHookVDotNet.ini`で設定しておく必要があります。詳しくは[SciprtHookVDotNetのwiki](https://github.com/scripthookvdotnet/scripthookvdotnet/wiki/User-Guides#configs)を参照して下さい。



## MODが動かない場合

ScriptHookV、Script Hook V .NETの導入に失敗している or バージョンが古い場合がほとんどです。
これらが正しく導入されているか確認してください。

それでも動かない場合は作者にログファイルを送ってもらえると調査がしやすいです。
GTA5.exeと同じディレクトリに以下のログファイルが出力されるかと思うので、これらをまとめて作者に送ってください

* ScriptHookV.log
* ScriptHookVDotNet-(日付).log
* InfernoScript.log

(これらログファイルがそもそも生成されていない場合は、ScriptHookV/Script Hook V.NETの導入に失敗してる可能性が高いです）


