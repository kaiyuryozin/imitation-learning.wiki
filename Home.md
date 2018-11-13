# [Welcome to the imitation-learning wiki!](https://github.com/carla-simulator/imitation-learning#conditional-imitation-learning-at-carla)
* CARLAでの条件付き模倣学習  
　CARLA上で実行される条件付き模倣学習AIを格納するリポジトリ。  
訓練されたモデルは、「[CARLA：Open Urban Driving Simulator](http://proceedings.mlr.press/v78/dosovitskiy17a/dosovitskiy17a.pdf)」papreで使用されているモデルです。
## Requirements
```
tensorflow_gpu 1.1 or more
numpy
scipy
carla 0.8.2
PIL
```
## Running
### Basically run:
```
$ python run_CIL.py
```
> carlaサーバーを実行している必要があります。
### 他のオプションを確認するには
```
$ python run_CIL.py --help
```
## Dataset

データセットは、[ここからダウンロード](https://drive.google.com/file/d/1hloAeyamYn-H6MfV1dRtY1gJPhkR55sY/view)できます。　24 GB  

データはHDF5ファイルに保存されています。各HDF5ファイルには200のデータポイントが含まれています。
HDF5には2つの「データセット」が含まれています。

｀images_center`: 　200x88解像度で保存されたRGB画像

`targets`:
 すべてのコントロールと測定値が収集されいます。 それらは`dataset`ベクトルに格納されています。  
1. Steer, float
1. Gas, float
1. Brake, float
1. Hand Brake, boolean
1. Reverse Gear, boolean
1. Steer Noise, float
1. Gas Noise, float
1. Brake Noise, float
1. Position X, float
1. Position Y, float
1. Speed, float
1. Collision Other, float
1. Collision Pedestrian, float
1. Collision Car, float
1. Opposite Lane Inter, float
1. Sidewalk Intersect, float
1. Acceleration X,float
1. Acceleration Y, float
1. Acceleration Z, float
1. Platform time, float
1. Game Time, float
1. Orientation X, float
1. Orientation Y, float
1. Orientation Z, float
1. High level command, int ( 2 Follow lane, 3 Left, 4 Right, 5 Straight)
1. Noise, Boolean ( If the noise, perturbation, is activated, (Not Used) )
1. Camera (Which camera was used)
1. Angle (The yaw angle for this camera)

## Paper

条件付き模倣学習を使用する場合は、ICRA 2018論文を引用してください。  

条件付き模倣学習によるエンドツーエンドの運転。  
Codevilla、Felipe and Muller、Matthias and Lopez、Antonio and Koltun、Vladlen and Dosovitskiy、Alexey。 ICRA 2018 [[PDF](http://vladlen.info/papers/conditional-imitation.pdf)]  

```
@inproceedings{Codevilla2018,
  title={End-to-end Driving via Conditional Imitation Learning},
  author={Codevilla, Felipe and M{\"u}ller, Matthias and L{\'o}pez,
Antonio and Koltun, Vladlen and Dosovitskiy, Alexey},
  booktitle={International Conference on Robotics and Automation (ICRA)},
  year={2018},
}
```

