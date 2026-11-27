# 『ゼロから学ぶPythonプログラミング』 正誤表

<!--
pandocでHTMLを作成した後、tableのwidth指定を削除しなければならない(sedにより自動化されている)。
-->

拙著『ゼロから学ぶPythonプログラミング』につきまして、以下のミスや修正点が見つかっております。ご迷惑をおかけして申し訳ありません。

他に誤りや修正すべき点を見つけた方は、[GitHubのIssue](https://github.com/kaityo256/python_zero/issues)にてご指摘いただければ幸いです。

最終更新日：2026年11月27日

## 第9刷正誤表

2025年12月8日以降の各章のREADME.mdの修正を以下にまとめました。ページ番号は確認後に記入するため、現在のファイル名と行数で示します。第7刷正誤表に記載済みの修正も含みます。

<!-- prettier-ignore -->
| ファイル名・行数 | 誤 | 正 |
| --- | --- | --- |
| p.75 | 1. aptitudeのインストール<br> まず、Debianのパッケージ管理ソフトウェアである`aptitude`をインストールする。最初のセルに以下を入力、実行せよ。冒頭の「!」を忘れないこと。<br>`!apt install aptitude`<br>最後に「Processing triggers for libc-bin (2.27-3buntu1) ...」などと表示され、実行が修了したら完了である。| 1. パッケージのアップデート<br>パッケージを更新する。まず、パッケージのアップデートをしよう。冒頭の`!`の入力を忘れないこと。<br>`!apt-get update -qq`<br> 最後に「W: Skipping acquire of configured file ...」という警告が出るが、無視して良い。 |
| p. 75 | 次に、先程インストールした`aptitude`を使ってMeCabと必要なライブラリをインストールする。最後の-yを忘れないように<br>`!aptitude install git make curl xz-utils file -y`<br>`!aptitude install mecab libmecab-dev mecab-ipadic-utf8 -y` | `!pip install -q mecab-python3 unidic-lite`でインストールする。出力例は「Building wheel for unidic-lite (setup.py) ... done」。 |
| `string/README.md:371` | 「MeCabのPythonバインディングのインストール」で`!pip install mecab-python3==1.0.8`を実行する。 | この手順を削除し、前項の`pip`コマンドでインストールする。以降の手順番号を一つずつ繰り上げる。 |
| `string/README.md:453` | `a[1] == u"一般"` | `a[1] ==u'普通名詞'` |
| `string/README.md:457` | `print(k + ":" + str(v))` | `print(f"{v}:{k}")` |
| `string/README.md:485` | `Processing triggers for fontconfig (2.12.6-0ubuntu2) ...` | `Processing triggers for fontconfig (2.15.0-1.1ubuntu2) ...` |
| `string/README.md:501` | `get_words`の説明には、空白を入れ忘れた場合の注意がない。 | `node.surface + " "`の`" "`に空白を入れ忘れると、ワードクラウドが正しく表示されないことを追記する。 |
| `string/README.md:510` | `a[1] == u"一般"` | `a[1] == u"普通名詞"` |
| `string/README.md:547` | ワードクラウドを友人に送り、タイトルを推定させる提案がない。 | 「好きな小説からワードクラウドを作って友人に送り、タイトルを推定させるのも面白い。」を追記する。 |
| `howtowork/README.md:63-70` | 加算のバイトコード例が`LOAD_CONST 3`、`LOAD_CONST 4`、`BINARY_ADD`で、説明も`BINARY_ADD`に基づいている。 | `LOAD_CONST 0 (3)`、`LOAD_CONST 0 (4)`、`BINARY_OP 0 (+)`に変更し、演算を指定する`BINARY_OP`の説明にする。 |
| `howtowork/README.md:85-87` | 逆ポーランド記法の説明で使う命令列が`LOAD_CONST 3`、`LOAD_CONST 4`、`BINARY_ADD`。 | 命令列を`LOAD_CONST 0 (3)`、`LOAD_CONST 0 (4)`、`BINARY_OP 0 (+)`に変更する。 |
| `howtowork/README.md:116-124` | `dis.dis("a * b + c")`の表示例に`BINARY_MULTIPLY`と`BINARY_ADD`がある。 | `RESUME`、`BINARY_OP 5 (*)`、`BINARY_OP 0 (+)`を含む表示例に更新する。 |
| `howtowork/README.md:139-147` | `dis.dis("a + b * c")`の表示例に`BINARY_MULTIPLY`と`BINARY_ADD`がある。 | `RESUME`、`BINARY_OP 5 (*)`、`BINARY_OP 0 (+)`を含む表示例に更新する。 |
| `howtowork/README.md:360-368` | 発展課題の`dis.dis("a + b * c")`の表示例に`BINARY_MULTIPLY`と`BINARY_ADD`がある。 | `RESUME`、`BINARY_OP 5 (*)`、`BINARY_OP 0 (+)`を含む表示例に更新する。 |
| `list/README.md:578-624` | 課題2が「オリジナルのフラクタル曲線」で、色付きフラクタル曲線は発展課題。 | 課題2を「色つきのフラクタル曲線」とし、「オリジナルのフラクタル曲線」を発展課題に移す。元の「完成したら、オリジナルのフラクタル図形も色付きにしてみよ。」は削除する。 |
| `list/README.md:590,617` | 色を変える箇所について、`draw_line_color`関数内であることだけを示す。 | `c = colors[0]`の行に「ここを後で修正する」と加え、ヒント1でも修正箇所を明示する。 |
| `list/README.md:624` | オリジナルのフラクタル曲線は「6つ目のセル」の`b`を変更する。 | 「6つ目もしくは8つ目のセル」の`b`を変更する。 |
| `list/README.md:634` | 見出し「内包表記」 | 見出し「内包表記について」 |
| `dp/README.md:348` | 「また、ここで得たカロリーは次の『発展課題：解の再構成』で使うので覚えておくこと。」 | この一文を削除する。 |

## 第7刷正誤表

主にGoogle Colabのアップデートにより、修正が必要になった箇所です。

<!-- prettier-ignore -->
| ページ番号 | 誤                                                                        | 正                                                                          |
| ---------- | ------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| p. 75      | `!apt install aptitude`                                                   | `!apt-get update -qq`                                                       |
| p. 76      | `!pip install mecab-python3==0.7`                                         | `!pip install mecab-python3==1.0.8`                                         |
| p. 76      | `!aptitude install git make curl xz-utils file -y`<br>`!aptitude install mecab libmecab-dev mecab-ipadic-utf8 -y` | 削除 |
| p. 76      | `!pip install mecab-python3==1.0.8` | `!pip install -q mecab-python3 unidic-lite` |
| p. 78      | `if a[0] == u"名詞" and a[1] == u"一般" and key != "":` | `if a[0] == u"名詞" and a[1] ==u'普通名詞' and key != "":` |
| p. 78      | `print(k + ":" + str(v))` | `print(f"{v}:{k}")` |
| p. 79      | `if a[0] == u"名詞" and a[1] == u"一般" and key != "":` | `if a[0] == u"名詞" and a[1] ==u'普通名詞' and key != "":` |
| p. 158     | 例えば`BINARY_ADD`は、「スタックから二つデータをポップし、それを足した結果をまたスタックにプッシュせよ」という命令だ。 | 例えば`BINARY_OP`は、「スタックから二つデータをポップし、指定した演算(今回は加算)を適用した結果をまたスタックにプッシュせよ」という命令だ。 |
| p. 158     | ![p158誤](fig/p158_error.png)                                             | ![p158正](fig/p158_correct.png)                                             |
| p. 158     | 図10.5の`BINARY_ADD`                                                      | `BINARY_OP (+)`                                                             |
| p. 159     | ![p159誤](fig/p158_error.png)                                             | ![p159正](fig/p158_correct.png)                                             |
| p. 160     | ![p160誤](fig/p160_error1.png)                                            | ![p160正](fig/p160_correct1.png)                                            |
| p. 160     | 図10.6の`BINARY_MULTIPLY`と`BINARY_ADD`                                   | `BINARY_OP (*)` と`BINARY_OP (+)`                                           |
| p. 160     | ![p160誤](fig/p160_error2.png)                                            | ![p160正](fig/p160_correct2.png)                                            |
| p. 165     | ![p165誤](fig/p165_error.png)                                             | ![p165正](fig/p165_correct.png)                                             |
| p. 181     | また、ここで得たカロリーは次の「発展課題：解の再構成」で使うので覚えておくこと。 | (削除) |

## 第5,6刷正誤表

以下の誤植は5,6刷のものです。

<!-- prettier-ignore -->
| ページ番号 | 誤                                                                                                             | 正                                                                                                                                                                                                   |
| ---------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| p. 27      | こうして「突然キレるガンジー」が誕生したのである。                                                             | こうして「突然キレるガンジー」が誕生した、というものだ。この話は広く信じられていたが、実際にはソフトウェア的にこのようなバグは発生しないと、Civilizationの制作者、シド・マイヤー自身が否定している。 |
| p. 27      | `https://note.mu/ruiu/n/n89d18450b1bb`                                                                         | 参考：Sid Meier's Memoir! A Life in Computer Games                                                                                                                                                   |
| p. 180     | 11.6.4の「8. メモ化再帰の実装」の以下のコード(2箇所)<BR> `if dic[(n, budget)] is not 0:  # 追加(1)`            | <BR>`if dic[(n, budget)] != 0:  # 追加(1)`                                                                                                                                                           |
| p. 182     | 11.6.5の「10. 解の再構成 get_menuの実装」の以下のコード<BR> `if calc is 0:`                                    | <BR>`if calc == 0:`                                                                                                                                                                                  |
| p. 182     | 11.6.5の「10. 解の再構成 get_menuの実装」の以下のコード<BR> `if dic[(n, budget)] is not dic[(n - 1, budget)]:` | <BR>`if dic[(n, budget)] != dic[(n - 1, budget)]:`                                                                                                                                                   |
| p. 224     | 以下の式の右辺第二項は$a$が不要<BR>$\displaystyle\frac{dC}{da} = \sum_i^N (2 a x_i^2 - 2a x_i y_i) = 0$        | <BR>$\displaystyle\frac{dC}{da} = \sum_i^N (2 a x_i^2 - 2 x_i y_i) = 0$                                                                                                                              |

## 第3,4刷正誤表

以下の誤植は第3,4刷及びKindle版でも未修正のものです。

<!-- prettier-ignore -->
| ページ番号 | 誤                                                                         | 正                                                                      |
| ---------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| p.47       | 図4.1に`a=[1]=4`とある<BR>![図4.1誤](fig/fig04_1_error.png)                | 正しくは`a[1]=4` <BR>![図4.1正](fig/fig04_1_correct.png)                |
| p.49       | 図4.3に`a=[1]=4`、`a=[1] #=> 4`とある<BR>![図4.3誤](fig/fig04_3_error.png) | 正しくは`b[1]=4`、`a[1] # => 4` <BR>![図4.3正](fig/fig04_3_correct.png) |
| p.50       | 図4.4の中央に`a=[4,5,6]`とある<BR>![図4.4誤](fig/fig04_4_error.png)        | 正しくは`b=[4,5,6]` <BR>![図4.4正](fig/fig04_4_correct.png)             |
| p.132      | ページ最後のコードに使われない`s2`がある<BR> ![p132誤](fig/p132_error.png) | 正しくは以下の通り<BR> ![p132正](fig/p132_correct.png)                  |

## 第2刷正誤表

以下の誤植は第2刷のもので、第3刷及びKindle版では修正されています。

<!-- prettier-ignore -->
| ページ番号 | 誤                                                                                                | 正                                                                                                   |
| ---------- | ------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| p.21       | 数式の右辺に添字$n$が抜けている。<BR>$x_{n+1} = x_n - \frac{x^3 - 1}{3x^2}$                       | $x_{n+1} = x_n - \frac{x_n^3 - 1}{3x_n^2}$                                                           |
| p.26       | 2.4.3発展課題の数式の右辺に添字$n$が抜けている。<BR>$x_{n+1} = x_n - \frac{x^4 - 1}{4x^3}$        | $x_{n+1} = x_n - \frac{x_n^4 - 1}{4x_n^3}$                                                           |
| p. 124     | 図8.3のインスタンス変数が`self.num`になっている。 <br> ![図8.3誤](fig/fig08_3_error2.jpg)         | 正しくは`self.__num`(図はインデントも間違っているので注意) <br> ![図8.3正](fig/fig08_3_correct2.jpg) |
| p. 206     | 2行目 「したがって、極限すれば物理学とは微分方程式を解く学問である。」                            | 「したがって、**極言**すれば物理学とは微分方程式を解く学問である。」                                 |
| p. 93      | 一番下の`Archive: popmap.zip`の記載されたボックスの色が入力を意味する青色                         | ボックスの色は出力を意味するベージュ                                                                 |
| p. 124     | 図8.3のクラスのコードが`self.num`となっている<BR> ![error](fig/fig08_3_error2.png)                | 正しくは `self.__num`と`num`にアンダースコアが二つ付く<BR><BR> ![error](fig/fig08_3_correct2.png)    |
| p. 140     | 9.3.2の2つ目のボックスの以下の記述<BR> `data = np.array([1,2,3])`                                 | `a = np.array([1,2,3])`                                                                              |
| p. 140     | 9.3.2の下から二つ目のボックスの以下の記述<BR> `print(data)`                                       | <BR>`print(a)`                                                                                       |
| p. 141     | 9.3.3の最初のボックスの以下の記述<BR> `data.shape # => (2,2)`                                     | <BR> `a.shape # => (2,2)`                                                                            |
| p. 177     | 「4. 貪欲法の実装」の`greedy`関数の11行目<BR>`print(f"{names[i]} {price[i]} Yen {cals[i]} kcal")` | (`price`→`prices`)<BR> `print(f"{names[i]} {prices[i]} Yen {cals[i]} kcal")`                         |

## 第1刷正誤表

以下の誤植については書籍版第1刷にあるものであり、第2刷及びKindle版では修正されています。

<!-- prettier-ignore -->
| ページ番号 | 誤                                                                                                                                        | 正                                                                                                                                            |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| p. ix      | Numpy                                                                                                                                     | NumPy (Pは大文字)                                                                                                                             |
| p. 10      | 「2. 五芒星の描画」のコードの2行目 <br>`draw = ImageDraw.raw(im)`                                                                         | <br> `draw = ImageDraw.raw(img)`                                                                                                              |
| p. 34      | 図3.2の「関数が作る」のが「ローカルグループ」「中から外を見ることはできない」「右側の矢印が右向き」<BR> ![図3.2誤](fig/fig03_2_error.jpg) | 「関数が作る」のは「ローカル**スコープ**」「中から外を見ることは**できる**」「右側の矢印は**左向き**」<BR>![図3.2正](fig/fig03_2_correct.jpg) |
| p. 41      | とすると、生成するイメージを大きくすると見やすくなる。                                                                                    | とすると、生成されるイメージが大きくなるため見やすくなる。                                                                                    |
| p. 61      | できたリストをb返せ                                                                                                                       | できたリストをb**に**返せ                                                                                                                     |
| p. 66      | 12行目 <br>「8ビットが0でない」                                                                                                           | <br>「8ビット**目**が0でない」                                                                                                                |
| p. 124     | 図8.3のクラスのコードのインデントが不正。 <br> ![図8.3誤](fig/fig08_3_error.jpg)                                                          | 正しいインデントは以下の通り。<br> ![図8.3正](fig/fig08_3_correct.jpg)                                                                        |
| p. 124     | 図8.4のメッセージが「`c = Counter()`」 <br> ![図8.4誤](fig/fig08_4_error.jpg)                                                             | 正しくは`c.count()` <br> ![図8.4正しい](fig/fig08_4_correct.jpg)                                                                              |
| p. 140     | Numpy                                                                                                                                     | NumPy (Pは大文字)                                                                                                                             |
| p. 141     | `np.zeros((2,2)))`                                                                                                                        | `np.zeros((2,2))` (右側の閉じカッコが一つ多い)                                                                                                |
| p. 156     | 8行目 「一方、プログラミング言語を逐次的に解釈して実行するのがスクリプト言語であり」                                                      | 「一方、プログラミング言語を逐次的に解釈して実行するのが**インタプリタ言語**であり」                                                          |
| p. 156     | 9行目 「多くのスクリプト言語はバイトコード（bytecode）と呼ばれる」                                                                        | 「多くの**インタプリタ言語**はバイトコード（bytecode）と呼ばれる」                                                                            |
| p. 161     | 図10.7のBINARY_MULTIPLYの箱のラベルが誤っている<br> ![図10.7誤](fig/fig10_7_error.jpg)                                                    | 正しくは以下の通り。<br> ![図10.7正](fig/fig10_7_correct.jpg)                                                                                 |
| p. 174     | 図11.6のAとCの間のコストが2 ![図11.6誤](fig/fig11_6_error.jpg)                                                                            | AとCの間のコストは7 ![図11.6正](fig/fig11_6_correct.jpg)                                                                                      |
| p. 174     | 図11.7のAとCの間のコストが2 ![図11.7誤](fig/fig11_7_error.jpg)                                                                            | AとCの間のコストは7 ![図11.6正](fig/fig11_7_correct.jpg)                                                                                      |
| p.184      | アッペルとハーケンは、四色問題問題を四色問題**問題**を                                                                                    | アッペルとハーケンは、四色問題四色問題を                                                                                                      |
| p. 188     | 「random.randint」から2行目<br>「これは6面サイコロを10回ふることを」                                                                      | <br>「これは6面サイコロを**5**回ふることを」                                                                                                  |
| p. 197     | 6行目「いま、先ほどの図で3の所属する会社と5の所属する会社を」                                                                             | 「**図12.6の下の図で**3の所属する会社と5の所属する会社を」                                                                                    |
| p. 209     | 「優位に立つため**ため**に必要」                                                                                                          | 「優位に立つために必要」                                                                                                                      |
| p. 240     | 「言われるの注意」                                                                                                                        | 「言われるの**で**注意」                                                                                                                      |
