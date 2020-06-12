# Web版fgosccnt のお手軽な使い方
ここではFGOの戦闘後のスクショから戦利品を自動カウントして周回カウンタ報告が作れるfgosccntを、開発環境等をインストールすること無しにお手軽に継続利用する環境を構築する方法を説明します

流れをイメージにするとこんな感じ:

![フロー](https://user-images.githubusercontent.com/62515228/84460494-07e12b80-aca5-11ea-8d16-2cb4a0a5afea.png)

* ①スマホ(タブレット)からPCにスクショを送信する
* ②PCでスクショをZIPファイルにする
* ③ZIPファイルをサイトに送信する
----
## ①スマホ(タブレット)からPCにスクショを送信する
単純にファイルを送れれば手段はなんでもいいですが、簡単なのは**自動的に同期する方法**です

ここでは iOS版FGOとWindows PCを使っていることを例に説明します  

iOSとWindows PCの場合は[Windows用 iCloud](https://support.apple.com/ja-jp/HT204283)をインストールするのがお手軽です  
以下はインストール後のWindows 8.1でのエクスプローラーの画面ですが、左側の「お気に入り」に登録された「iCloudフォト」の「ダウンロード」をクリックすると表示されるフォルダにスクショを撮影するたびファイルが送り込まれるようになります

![iCloudフォト](https://user-images.githubusercontent.com/62515228/84461444-6d361c00-aca7-11ea-9fdf-a40d9aa43341.png)

## ②PCでスクショをZIPファイルにする
これも簡単な操作でできます  

スクショファイルを選択したらマウスの右クリックででてくるメニューから「送る(N)」→「圧縮(ZIP形式)フォルダ」を選択するだけです

![ZIP圧縮](https://user-images.githubusercontent.com/62515228/84461810-5b08ad80-aca8-11ea-8e99-a0fd97d2b054.png)

## ③ZIPファイルをサイトに送信する
[Web版fgosccnt](https://fgojunks.max747.org/fgosccnt/)にアクセスして、「ファイルを選択」ボタンを押して、先ほど作成したZIPファイルを選択して「送信」ボタンを押しましょう

![送信場面](https://user-images.githubusercontent.com/62515228/84462153-3e20aa00-aca9-11ea-8d38-b7512513623f.png)

数分時間がかかりますが、スクショを読み上げて周回カウンタ報告を作ってくれます

[実行例](https://fgojunks.max747.org/fgosccnt/results/34a52e86-de71-413c-a816-f60b7e069de6/)
