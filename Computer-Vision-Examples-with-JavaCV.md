# Introduction
AsTeRICS has several computer vision plugins (e.g. [XFacetrackerLK](http://asterics.github.io/AsTeRICS/webapps/WebACS/help/index.html?plugins&sensors/XFacetrackerLK.htm) for face tracking).

To simplify the development of such plugins and adding crossplatform support easily, AsTeRICS 3.0 uses a subset of [JavaCV 1.3](https://github.com/bytedeco/javacv/tree/1.3). Additionally, the [computervision service](https://github.com/asterics/AsTeRICS/tree/v3.0/ARE/services/ComputerVision/src/main/java/eu/asterics/mw/computervision) provides helper classes for frame grabbing, face detection and frame visualization.

## JavaCV 
[JavaCV](https://github.com/bytedeco/javacv/tree/1.3) is a Java wrapper for commonly used computer vision libraries and uses [JavaCPP technology](https://github.com/bytedeco/javacpp) for the binding of native libraries (based on JNI). [JavaCPP Presets](https://github.com/bytedeco/javacpp-presets/tree/1.3) define the respective bindings (e.g. OpenCV, FFmpeg, OpenKinect, videoInput, flandmark, ARToolkitPlus, …) that can then be used within Java.

# References
* [Source code of class XFacetrackerLK](https://github.com/asterics/AsTeRICS/blob/v3.0/ARE/components/sensor.XfacetrackerLK/src/main/java/eu/asterics/component/sensor/XfacetrackerLK/XFacetrackerLKInstance.java)
* [JavaCV 1.3]((https://github.com/bytedeco/javacv/tree/1.3))
* [computervision service](https://github.com/asterics/AsTeRICS/tree/v3.0/ARE/services/ComputerVision/src/main/java/eu/asterics/mw/computervision)

# Prerequisites
* [AsTeRICS 3.0 installed](https://github.com/asterics/AsTeRICS/releases/tag/v3.0)
* Java IDE ([Eclipse](http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/neon3) recommended)
* [Java Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

# Preparation
This tutorial demonstrates how to use the APIs for computer vision tasks in AsTeRICS. The tutorial does not show how to create an [AsTeRICS plugin](https://github.com/asterics/AsTeRICS/wiki/Plugin-Development) where the API would be used normally.

1. Start Eclipse
2. Create a new Java project (```File/New/Java Project```)
3. Add the following libraries to the build configuration (```Project/Properties/Java Build Path/Libraries```)

  * ```<ARE baseURI>/asterics.ARE.jar```
  * ```<ARE baseURI>/asterics.mw.computervision.jar```
  * ```<ARE baseURI>/javacv-1.3.0-basic-windows.jar``` (on Linux/Mac OSX use ```javacv-1.3.0-basic-linux|macosx.jar```)
  * ```<ARE baseURI>/../APE/lib/commons-io-2.4.jar```
  * ```<ARE baseURI>/../APE/lib/commons-codec-1.11.jar```


![Build path dialog with external libraries](https://github.com/asterics/AsTeRICS/wiki/img/JavaCV/BuildPath.JPG)

4. Create a main class ```FaceDetectionExample``` and copy and paste the following template code into it

```java
import java.awt.Dimension;
import java.awt.Point;

//Imports OpenCV wrapper (classes, methods and constants)
import static org.bytedeco.javacpp.opencv_core.*;
import static org.bytedeco.javacpp.opencv_imgproc.*;
import org.bytedeco.javacv.FrameGrabber;

import eu.asterics.mw.computervision.FaceDetection;
import eu.asterics.mw.computervision.GrabbedImageListener;
import eu.asterics.mw.computervision.SharedCanvasFrame;
import eu.asterics.mw.computervision.SharedFrameGrabber;

public class FaceDetectionExample implements GrabbedImageListener {
  //Utility class which simplifies face detection and drawing.
  FaceDetection faceDetection=new FaceDetection();
  
  //Define camera device and id for frame display window.
  String camDeviceKey="1";
  String canvasInstanceId="FaceDetectionExample";
  
  //CvPoint is an OpenCV structure for describing point: https://docs.opencv.org/3.2.0/dc/dd1/structCvPoint.html
  //We can allocate native arrays using constructors taking an integer as argument.
  CvPoint hatPoints = new CvPoint(3);
  
  public static void main(String[] args) throws Exception {
    FaceDetectionExample faceDetectionExample=new FaceDetectionExample();
    faceDetectionExample.start();
  }

  public FaceDetectionExample() {    
  }
  
  public void start() throws Exception {
  }
  
  public void stop() {
  }

  /**
   * Listener method which is called for each grabbed frame.
   */
  @Override
  public void imageGrabbed(IplImage frame) {
  }
}

```




