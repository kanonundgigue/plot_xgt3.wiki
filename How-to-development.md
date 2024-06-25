開発する時は、下記のように設定することでlocalのモジュールをインポートします。

```Python
import sys
import os

# プロジェクトのルートディレクトリを指定
project_path = '~/Work/plot_xgt3'
sys.path.append(project_path)

# 必要なモジュールをインポート
from plot_xgt3 import quick_plot
```