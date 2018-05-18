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
 
#画像読み込みと変換                                                                                                                                       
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

# 輪郭と外接矩形
下記のコードは輪郭を検出するための画像の前処理です。 
最初に画像をグレースケールに変換し、そこにガウスぼかしを適用して単純化とノイズの除去を行います。これは前処理の一般的な形式で、画像を扱う際は、大抵の場合、これを最初に行います。  
[こちら](https://postd.cc/image-processing-101/)のページにあるコインの画像を拾ってきて表示させてみましょう。  

```python
import cv2, matplotlib                                                                                                                                    
import numpy as np
import matplotlib.pyplot as plt

#画像ファイル読み込みと変換
img = cv2.imread('画像のパス')
coins_gray = cv2.cvtColor(img, cv2.COLOR_RGB2GRAY)
coins_preprocessed = cv2.GaussianBlur(coins_gray, (5, 5), 0)
 
#閾値処理
 _, coins_binary = cv2.threshold(coins_preprocessed, 130, 255, cv2.THRESH_BINARY)

#白と黒の部分の色を反転と変換
coins_binary = cv2.bitwise_not(coins_binary)
threshold_coins = cv2.cvtColor(coins_binary, cv2.COLOR_GRAY2RGB)

#表示
plt.imshow(threshold_coins)
plt.show()                      
```

### 輪郭の検出

(続く)
# 参考リンク
・[画像処理入門講座 : OpenCVとPythonで始める画像処理](https://postd.cc/image-processing-101/)←ほとんどこちらのページからの引用です