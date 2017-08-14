# **face模块函数释意**
***
## 1:defineTemplates
```
//该类定义了WFaceDetector,WFaceExtractor,WFaceRenderer模板类
DEFINE_TEMPLATE_DATUM(WFaceDetector);
DEFINE_TEMPLATE_DATUM(WFaceExtractor);
DEFINE_TEMPLATE_DATUM(WFaceRenderer);
```
## 2:faceDetector
```
1:std::vector<Rectangle<float>> FaceDetector::detectFaces(const Array<float>& poseKeypoints, const float scaleInputToOutput) const 	//获取图像中所有人的脸部关键点的矩形区域

2：inline Rectangle<float> getFaceFromPoseKeypoints(const Array<float>& poseKeypoints, const unsigned int personIndex, const unsigned int neck,
                                                     const unsigned int headNose, const unsigned int lEar, const unsigned int rEar,
                                                     const unsigned int lEye, const unsigned int rEye, const float threshold)  		//获取图像中某个人的脸部关键点的矩形区域
```
## 3:faceExtractor
```
1:void FaceExtractor::initializationOnThread() 		//初始化caffe网络，初始化HeatMaps extractor blob and layer，初始化Pose extractor blob and layer

2:Array<float> FaceExtractor::getFaceKeypoints() const //返回脸部关键点

3：void FaceExtractor::checkThread() const 		//检查线程

4：void FaceExtractor::forwardPass(const std::vector<Rectangle<float>>& faceRectangles, const cv::Mat& cvInputData, const float scaleInputToOutput)//获取脸部关键点
```
## 4:faceRenderer
```
1:void FaceRenderer::initializationOnThread() 							//给pGpuFace和spGpuMemoryPtr分配内存空间

2：void FaceRenderer::renderFace(Array<float>& outputData, const Array<float>& faceKeypoints) 	//根据不同的渲染模式，分别选择GPU或者CPU渲染脸部关键点

3：void FaceRenderer::renderFaceGpu(Array<float>& outputData, const Array<float>& faceKeypoints) //在GPU上对脸部关键点渲染

4：void FaceRenderer::renderFaceCpu(Array<float>& outputData, const Array<float>& faceKeypoints) //在CPU上对脸部关键点进行渲染
```
## 5:renderFace
```
1：void renderFaceKeypointsCpu(Array<float>& frameArray, const Array<float>& faceKeypoints, const float renderThreshold) //对脸部关键点渲染
```
## 6:renderFacecu
```
1:    __global__ void renderFaceParts(float* targetPtr, const int targetWidth, const int targetHeight,
                                    const float* const facePtr, const int numberPeople, const float threshold,
                                    const float alphaColorToAdd) 						   //渲染脸部关键点和关键点之间的连接线

2： void renderFaceKeypointsGpu(float* framePtr, const Point<int>& frameSize, const float* const facePtr,
                                const int numberPeople, const float renderThreshold, const float alphaColorToAdd)  //调用renderFaceParts对脸部关键点渲染
```
## 7:wFaceDeterctor
```
1：void WFaceDetector<TDatums>::work(TDatums& tDatums) //检测脸的区域，其中启用了一个轮廓检测加速的功能
```


