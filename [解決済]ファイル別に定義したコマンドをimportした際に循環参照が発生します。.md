# 循環参照の原因

```python:app.py
# app.py
import command
bolt_app = App(...)
```
```python:command.py
# command.py
from app import bolt_app

@bolt_app.command("/test")
def ...
```
上記の例であれば
1.app.py1行目の`import command`が呼び出される。
2.command.py1行目の`from app import bolt_app`が呼び出される。
3..app.pyのbolt_appが定義されている行(例では2行目)までスクリプトが読み込まれるので`import command`が呼び出される。
4.以下ループ。

# 循環参照の解決法
bolt_appはapp.pyの2行目で定義されているのでループを避けるにはbolt_appの後ろにimport文を書けば解決します。
もっとより良い方法が分かれば追記します。

## よくわからん場合
コマンドのimportは行末で行えば良い。
