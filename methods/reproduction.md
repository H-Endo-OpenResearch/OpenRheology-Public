# 初版の配布物と計算例を照合する

## 配布物・公開資料の照合

公式の一括ZIPを展開すると，5冊のPDFと別添ZIPが同じ階層に置かれる．一括ZIP自体も含めた固定名・サイズ・SHA-256は[配布台帳](../edition/v1.0.0/distribution.csv)にある．7点を同じフォルダに置き，そこを作業ディレクトリにして，配布物用のSHA256SUMS.txtを指定して照合する．本リポジトリの全収録物には別の[照合表](../SHA256SUMS.txt)を用意した．こちらはルートディレクトリで実行する．

```sh
sha256sum -c SHA256SUMS.txt
```

## 第24章と第30章

Python 3.12.16，NumPy 2.3.5，SciPy 1.17.0で再検算した．空の作業ディレクトリを用意して[計算別添](../examples/Rheology_Supplement2_Data.zip)を展開する．以下は展開先のREADME.mdと同じ階層で使う．既存ファイルを上書きしないため，第24章の出力には新しい名前を指定する．

```sh
python drafts/chapters/ch24/examples/analysis_example.py --output reproduced-24.json
python verification/CH30_POISEUILLE_EXAMPLE_V01.py > reproduced-30.txt
```

第24章の比較対象は `drafts/chapters/ch24/examples/result.json`，第30章は `poiseuille_results.txt` である．同じ環境ではいずれも保存版とバイト一致した．環境や改行形式が違う場合，第24章は5入力のSHA-256，数値370個を比較する．今回用いた数値許容誤差は相対 $10^{-6}$，絶対 $10^{-8}$ で，観測された最大絶対差は0だった．第30章は3つの流動指数×6分割条件，すべり条件の行，ヘッダーを合わせた20行を比較できる．[別添17ファイルの照合表](../examples/members.csv)

同じ展開先で次の2本を実行すると，制作時の作図原本から第24章14図，第30章15図を生成する．今回は全29図が制作履歴のいずれかの版にバイト一致し，うち10図が初版掲載SVGにも一致した．残りには後続工程の作図・ラベル・組版変更がある．第24章はMatplotlib 3.10.8を使用した．

```sh
python production/plot_ch24.py
node production/plot_ch30.mjs
```

## 19図の独立再作図

[図ごとの本文式・条件・指紋](../figures/redraws.csv)と[数値パラメータ](../figures/redraw-parameters.json)を公開した．空の辞書は，別に数値定数を指定していない図である．[検算表](../verification/redraw-checks.csv)には各項目の単位，計算列または測定値，独立期待値，許容誤差，制作時と今回の結果がある．たとえば図11.2.1は $G=1000$ Pa，$\eta=2000$ Pa·s であり，Maxwell緩和時間は $\eta/G=2$ sとなる．掲載曲線・図説と照合できる．この97件の再実行には保管中の19入力CSVと検証コードを使った．公開資料からは式・条件・期待値による追試ができる．当該コードや入力原本の頒布は含まない．
