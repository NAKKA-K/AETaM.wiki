# はじめに
こちらの記事は開発環境があらかじめ揃っているものとして話を進めて行きます。  

# 構成要素
`cv2`,`numpy`,`matplotlib`の3つです。  
インストールしてないものがあれば`pip`でインストールしてください。  
pipがない場合は[こちら](https://www.python-izm.com/tips/pip/)などを参考にしてインストールを行ってください。  

# 画像表示
下記のコードは画像を表示するだけのプログラムです。
```python
import cv2, matplotlib
matplotlib.use('tkagg')
import numpy as np
import matplotlib.pyplot as plt
       
#画像ファイルオープン
img = cv2.imread('表示させたい画像のパス')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)                                                                                                                
       
#画像表示
plt.imshow(img)
plt.show()
```
ちなみに、`matplotlib.use(tkagg)`は省略することが可能です。  
省略する場合はまずmatplotlibrcの場所を探しましょう。シェルなどで入ってもらって、,matplotlibをインポートしてから`matplotlib.matplotlib_fname()`を打つと`matplotlibrc`の存在する場所がわかるはずです。
matplotlibrcを見つけたら、`backend:tkagg`をどこかに記述してください。  

(続く)