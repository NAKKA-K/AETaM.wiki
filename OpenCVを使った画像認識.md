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
       
#画像ファイル読み込みとRGB変換
img = cv2.imread('表示させたい画像のパス')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)                                                                                                                
       
#画像表示
plt.imshow(img)
plt.show()
```
ちなみに、`matplotlib.use(tkagg)`は省略することが可能です。  
省略する場合はまずmatplotlibrcの場所を探しましょう。シェルなどで入ってもらって、,matplotlibをインポートしてから`matplotlib.matplotlib_fname()`を打つと`matplotlibrc`の存在する場所がわかるはずです。
matplotlibrcを見つけたら、`backend:tkagg`をどこかに記述してください。  
次の項目からはmatplotlib.use(tkagg)を省略して記述します。  

# 閾値処理について
閾値とは境目になる値のことです。そして閾値処理とは画素値が閾値より大きければある色(白色)を割り当て，そうでなければ別の色(黒色)を割り当てることです。  
なんとなく文ではわかりにくいと思うので実際にコードを書いて目で見てみましょう。  
```python
import cv2, matplotlib
import numpy as np
import matplotlib.pyplot as plt
 
#画像読み込みとRGB変換                                                                                                                                       
img = cv2.imread('画像のパス')
gray_img = cv2.cvtColor(img, cv2.COLOR_RGB2GRAY)

#閾値処理(thresholdの引数については左からRGB変換させた画像、閾値、閾値より大きい値の部分の白色、２値化するための方法)
_,threshold_img = cv2.threshold(gray_img, 60, 255 , cv2.THRESH_BINARY)

#余分な色が残ってしまうためGRAY2RGBに変換
threshold_img = cv2.cvtColor(threshold_img, cv2.COLOR_GRAY2RGB)

#表示
plt.imshow(threshold_img)
plt.show()
```
表示させると、黒と白の部分で分かれていると思います。  
このようにあらかじめ値を設定し、その値以上か以下かの二つに分けることができるのが閾値処理です。　  
(続く)
# 