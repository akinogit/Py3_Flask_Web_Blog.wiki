## Hello worldまでやってみる
### 参考資料
[Flask公式](http://flask.pocoo.org/docs/1.0/quickstart/)
### 環境
* MacOS
* Python3系（できれば最新）
* Flask1.1.1(できれば最新)


### 環境構築 
#### 作業ディレクトリを作成し仮想環境を作成 
 　mkdir プロジェクト名  
 　cd プロジェクト名  
 　Python3 -m venv env  
 　source env/bin/activate  
#### Flaskをインストール  
　pip install flask

### 動かしてみる  
　home.py (ホームパイ)  

まとめてコミットしちゃったので最初だけ記載  
from flask import Flask  
app = Flask(__name__)  
  
@app.route('/')  
def hello_world():  
　　　return 'Hello World'


