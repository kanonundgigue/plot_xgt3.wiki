# plot_xgt3

このパッケージでは、MIROCの出力ファイル（gtool3）をPythonでさくっと読み込んで描画することができます。

## Usage

使い方を日本語でまとめています。関数を読み込んだChatGPT4oによる作文を基本としています。

### `quick_plot` 関数の使い方

#### 概要

`quick_plot`関数は、指定されたファイルからデータを読み込み、指定されたプロジェクションでカラーマップをプロットするための関数です。この関数は、データの読み込み、プロットの設定、描画および保存を行います。

#### 引数

- `filename (str)`: データファイルのパス。
- `levels (list)`: カラーマップの等高線レベル。
- `title (str, optional)`: プロットのタイトル。デフォルトは空文字列。
- `colorbar_orientation (str, optional)`: カラーバーの方向（'horizontal' または 'vertical'）。デフォルトは 'horizontal'。
- `figsize (tuple, optional)`: 図のサイズ（幅、高さ）。デフォルトは (10, 5.5)。
- `figure_name (str, optional)`: 図を保存するファイル名。デフォルトは "tmp.png"。
- `save_fig (bool, optional)`: 図をファイルに保存するかどうか。デフォルトは False。
- `central_longitude (int, optional)`: 地図投影の中央経度。デフォルトは 180。
- `cmap (str, optional)`: プロットに使用するカラーマップ。デフォルトは 'viridis'。
- `year (int, optional)`: データをスライスする年。デフォルトは None。
- `month (int, optional)`: データをスライスする月。デフォルトは None。
- `day (int, optional)`: データをスライスする日。デフォルトは None。

#### 使用例

```python
from plot_xgt3 import quick_plot

# データファイルのパス
filename = "data_file.gt3"
# カラーマップの等高線レベル
levels = [1, 2, 3, 4, 5]
# プロットのタイトル
title = "Sample Plot"
# カラーマップ
cmap = 'plasma'

quick_plot(filename, levels=levels, title=title, cmap=cmap, year=2023, month=1)
```

---

### `Gtool3DataLoader` クラスの使い方

#### 概要

`Gtool3DataLoader`クラスは、指定されたファイルからデータを読み込むためのクラスです。このクラスは、`DataLoader`抽象基底クラスを継承しています。

#### メソッド

- `load_data(self, filename)`: 指定されたファイルからデータを読み込みます。

#### 使用例

```python
from plot_xgt3.data_loader import Gtool3DataLoader

# インスタンスの作成
loader = Gtool3DataLoader()
# データの読み込み
data = loader.load_data("data_file.gt3")
```

---

### `ContourPlotter` クラスの使い方

#### 概要

`ContourPlotter`クラスは、指定されたデータをカラーマップとしてプロットするためのクラスです。このクラスは、`Plotter`抽象基底クラスを継承しています。

#### メソッド

- `plot_data(self, data, levels, title, colorbar_orientation, figsize, figure_name, save_fig, central_longitude, cmap)`: 指定されたパラメータに基づいてデータをプロットします。

#### 使用例

```python
from plot_xgt3.plotter import ContourPlotter
import xgt3

# データの読み込み
file = xgt3.Gtool3("data_file.gt3")
data = file.open()

# インスタンスの作成
plotter = ContourPlotter()

# プロットの設定
levels = [1, 2, 3, 4, 5]
title = "Sample Plot"
colorbar_orientation = 'horizontal'
figsize = (10, 5.5)
figure_name = "plot.png"
save_fig = True
central_longitude = 180
cmap = 'viridis'

# データのプロット
plotter.plot_data(data, levels, title, colorbar_orientation, figsize, figure_name, save_fig, central_longitude, cmap)
```

---

### エラーハンドリングデコレータ

#### 概要

エラーハンドリングデコレータは、関数実行時に発生する`KeyError`をキャッチし、適切なエラーメッセージを表示します。

#### 使用例

デコレータは既に`quick_plot`関数に適用されていますので、ユーザーが特別な操作をする必要はありません。

```python
def error_handling_decorator(func):
    def wrapper(*args, **kwargs):
        try:
            return func(*args, **kwargs)
        except KeyError as e:
            print(f"Error: The specified date (year={kwargs.get('year')}, month={kwargs.get('month')}, day={kwargs.get('day')}) does not exist in the dataset. Please check the data file and the date parameters.")
    return wrapper
```
