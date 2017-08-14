# **Hand模块函数释义**
***
# 1:defineTemplates
```
//定义WHandDetector, WHandDetectorFromTxt,WHandDetectorTracking,WHandDetectorUpdate,WHandExtractor,WHandRenderer模板类   
DEFINE_TEMPLATE_DATUM(WHandDetector);
DEFINE_TEMPLATE_DATUM(WHandDetectorFromTxt);
DEFINE_TEMPLATE_DATUM(WHandDetectorTracking);
DEFINE_TEMPLATE_DATUM(WHandDetectorUpdate);
DEFINE_TEMPLATE_DATUM(WHandExtractor);
DEFINE_TEMPLATE_DATUM(WHandRenderer);
```
# 2:handDetector
```
1:inline Rectangle<float> getHandFromPoseIndexes(const Array<float>& poseKeypoints, const unsigned int person, const unsigned int wrist,
                                                   const unsigned int elbow, const unsigned int shoulder, const float threshold) 		//返回某一个人的左或右手的检测区域

2：inline std::array<Rectangle<float>, 2> getHandFromPoseIndexes(const Array<float>& poseKeypoints, const unsigned int person,
                                                                  const unsigned int lWrist, const unsigned int lElbow, const unsigned int lShoulder,
                                                                  const unsigned int rWrist, const unsigned int rElbow, const unsigned int rShoulder,
                                                                  const float threshold) 					 		//返回左右手的检测区域

3：float getAreaRatio(const Rectangle<float>& rectangleA, const Rectangle<float>& rectangleB) 							//求两个矩形的交集和两个矩形的较小面积的比例

4：void trackHand(Rectangle<float>& currentRectangle, const std::vector<Rectangle<float>>& previousHands)					  //对当前检测出来的矩形位置和宽高修正

5：std::vector<std::array<Rectangle<float>, 2>> HandDetector::detectHands(const Array<float>& poseKeypoints, const float scaleInputToOutput) const //返回图像中所有人的左右手所处于的区域

6：std::vector<std::array<Rectangle<float>, 2>> HandDetector::trackHands(const Array<float>& poseKeypoints, const float scaleInputToOutput)     //利用先前检测出的手势位置对当前所有手势矩形位置和尺寸进行修正

7：void HandDetector::updateTracker(const std::array<Array<float>, 2>& handKeypoints, const unsigned long long id) 				//更新所有人的左右手的mHandLeftPrevious的矩形

8：std::array<unsigned int, (int)HandDetector::PosePart::Size> HandDetector::getPoseKeypoints 							//由手的关键点的字符串得到手的关键点指数
```
# 3:handDetectorFromTxt
```
1:std::vector<std::string> getTxtPathsOnDirectory(const std::string& txtDirectoryPath) //获取txt的路径

2：std::vector<std::array<Rectangle<float>, 2>> HandDetectorFromTxt::detectHands()    //检测所有人的左右手的矩形区域
```
# 4:handExtractor
```
1: void cropFrame(Array<float>& handImageCrop, cv::Mat& affineMatrix, const cv::Mat& cvInputData, const Rectangle<float>& handRectangle,
                   const int netInputSide, const Point<int>& netOutputSize, const bool mirrorImage) 	//将输入图像映射到手部图像

2：void connectKeypoints(Array<float>& handCurrent, const float scaleInputToOutput, const int person, const cv::Mat& affineMatrix,
                          const float* handPeaks) 							//获取单人手部关键点位置和得分

3：Rectangle<float> getHandRectangle(Array<float>& handCurrent, const int person, const float increaseRatio,
                                      const int handNumberParts, const float thresholdRectangle,
                                      const Rectangle<float>& previousHandRectangle = Rectangle<float>{}) //获取修正后的手部矩阵

4：void HandExtractor::initializationOnThread() 							//Caffe层初始化，获取HeatMaps和Pose的blob和layer

5:void HandExtractor::forwardPass(const std::vector<std::array<Rectangle<float>, 2>> handRectangles, const cv::Mat& cvInputData,
                                    const float scaleInputToOutput) 					//检测当前的手部关键点

6：std::array<Array<float>, 2> HandExtractor::getHandKeypoints() const 					//获取当前的手部关键点

7：void HandExtractor::checkThread() const                                                              //检查mThreadId线程是否为std::this_thread::get_id()

8：void HandExtractor::detectHandKeypoints(Array<float>& handCurrent, const float scaleInputToOutput, const int person,
                                            const cv::Mat& affineMatrix) 				//获取当前的手部关键点
```
# 5:handRenderer
```
1:void HandRenderer::initializationOnThread() 											//在GPU寄存器上为渲染分配空间

2：void HandRenderer::renderHand(Array<float>& outputData, const std::array<Array<float>, 2>& handKeypoints)    		//根据渲染模式，选择在CPU或GPU上渲染

3：void HandRenderer::renderHandCpu(Array<float>& outputData, const std::array<Array<float>, 2>& handKeypoints) const		//在CPU上渲染

4：void HandRenderer::renderHandGpu(Array<float>& outputData, const std::array<Array<float>, 2>& handKeypoints)     		//在GPU上渲染
```
# 6:renderHand
```
1:void renderHandKeypointsCpu(Array<float>& frameArray, const std::array<Array<float>, 2>& handKeypoints,
                                const float renderThreshold)    //对手部关键点渲染
```
# 7:renderHandcu
```
1:__global__ void renderHandsParts(float* targetPtr, const int targetWidth, const int targetHeight,
                                     const float* const handsPtr, const int numberHands,
                                     const float threshold, const float alphaColorToAdd)  			//渲染手部关键点

2:void renderHandKeypointsGpu(float* framePtr, const Point<int>& frameSize, const float* const handsPtr,
                                const int numberHands, const float renderThreshold, const float alphaColorToAdd) //在GPU上调用函数1渲染手部关键点
```




