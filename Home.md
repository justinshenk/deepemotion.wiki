## Facial Expression Recognition

DeepEmotion uses [FER](https://github.com/justinshenk/fer) to

* split videos into frames
* subsample every 20th frame for the demo
* detect the (first) face
* detect emotions with [Peltarion](peltarion.com) API.

DeepEmotion currently only supports single faces. Faces are detected using the Viola-Jones algorithm from OpenCV. 

![video-demo_mid.gif](https://github.com/justinshenk/DeepEmotion/blob/master/video-demo_mid.gif)

