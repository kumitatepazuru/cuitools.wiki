### input(text, n# ormal=False, textcolor="\033[38;5;10m", dotcolor="\033[38;5;7m", usercolor="\033[38;5;12m", dot=True)

### これは何？

python3標準inputの進化形です。

### 引数の解説

text        表示したいtext(質問文)をStr形式で渡します。

normal      False(デフォルト)にすると文字がnormal、TrueにするとBoldになります。

textcolor   文字の色を[このサイト](https://qiita.com/PruneMazui/items/8a023347772620025ad6#%E5%87%BA%E5%8A%9B%E8%89%B2%E3%81%AE%E5%A4%89%E6%9B%B4%E6%8B%A1%E5%BC%B5)にそって指定します。デフォルトは黃緑です。

dotcolor    質問文とと答えの間のドット(":")の色を[このサイト](https://qiita.com/PruneMazui/items/8a023347772620025ad6#%E5%87%BA%E5%8A%9B%E8%89%B2%E3%81%AE%E5%A4%89%E6%9B%B4%E6%8B%A1%E5%BC%B5)にそって指定します。デフォルトは暗い白です。

usercolor   答えの文字の色を[このサイト](https://qiita.com/PruneMazui/items/8a023347772620025ad6#%E5%87%BA%E5%8A%9B%E8%89%B2%E3%81%AE%E5%A4%89%E6%9B%B4%E6%8B%A1%E5%BC%B5)にそって指定します。デフォルトは明るい青です。

dot         ドット(":")を表示するかを指定しますTrueで表示Falseで非表示です。