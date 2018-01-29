Welcome to the rbx1 wiki!

* `git clone https://github.com/josephchen5/rbx1.git -b indigo-devel`
* `cd ..`
* `rosdep install --from-paths src --ignore-src`
### 使用直線前進1公尺 校正輪子直徑尺寸量測誤差
* `rosrun rbx1_nav calibrate_linear.py`
* `rosrun rqt_reconfigure rqt_reconfigure`
### 使用旋轉360度  校正兩輪之間距離尺寸量測誤差
* `rosrun rbx1_nav calibrate_angular.py`
* `rosrun rqt_reconfigure rqt_reconfigure`

