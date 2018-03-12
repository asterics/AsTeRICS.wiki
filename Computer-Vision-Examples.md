# Introduction
AsTeRICS has several computer vision plugins (e.g. [XFacetrackerLK](http://asterics.github.io/AsTeRICS/webapps/WebACS/help/index.html?plugins&sensors/XFacetrackerLK.htm) for face tracking).

To simplify the development of such plugins and adding crossplatform support easily, AsTeRICS 3.0 uses a subset of [JavaCV 1.3](https://github.com/bytedeco/javacv/tree/1.3). Additionally, the [computervision service](https://github.com/asterics/AsTeRICS/tree/v3.0/ARE/services/ComputerVision/src/main/java/eu/asterics/mw/computervision) provides helper classes for frame grabbing, face detection and frame visualization.

## JavaCV 
[JavaCV](https://github.com/bytedeco/javacv/tree/1.3) is a Java wrapper for commonly used computer vision libraries and uses [JavaCPP technology](https://github.com/bytedeco/javacpp) for the binding of native libraries (based on JNI). [JavaCPP Presets](https://github.com/bytedeco/javacpp-presets/tree/1.3) define the respective bindings, e.g. OpenCV, FFmpeg, OpenKinect, videoInput, flandmark, ARToolkitPlus, …, that can then be used within Java.



