# **utilities模块函数释义**
***
## 1:cuda
```
1:void cudaCheck(const int line, const std::string& function, const std::string& file) //若运行异常，将异常信息打印到指定文件

2：int getGpuNumber() 									//获取运行的设备数

3：dim3 getNumberCudaBlocks(const Point<int>& frameSize, const dim3 numberCudaThreads) //返回Cuda块的数目

4：std::pair<dim3, dim3> getNumberCudaThreadsAndBlocks(const Point<int>& frameSize) //返回Cuda块的数目以及每块对应的线程数
```
## 2:errorAndLog
```
//主要记录错误信息的日志
1:bool checkIfErrorHas(const ErrorMode errorMode)                                                                                                //判断如果为errorMode和ErrorMode::All两种模式，返回false

2:std::string createFullMessage(const std::string& message, const int line = -1, const std::string& function = "", const std::string& file = "") //创建完整信息

3：std::string getTime()  															//获取时间

4：void fileLogging(const std::string& message) 												//将信息写到日志上

5：void error(const std::string& message, const int line, const std::string& function, const std::string& file) 				//错误信息按照设定的格式打印出来

6：void log(const std::string& message, const Priority priority, const int line, const std::string& function, const std::string& file) 		//如果优先级大于设定的阈值，就打印对应该优先级的信息出来

7：std::vector<ErrorMode> ConfigureError::getErrorModes() 											//返回错误模式

8：void ConfigureError::setErrorModes(const std::vector<ErrorMode>& errorModes) 								//设定错误模式

9：Priority ConfigureLog::getPriorityThreshold() 												//获取优先级的阈值

10：const std::vector<LogMode>& ConfigureLog::getLogModes() 											//获取日志的模式

11：void ConfigureLog::setPriorityThreshold(const Priority priorityThreshold) 									//设置错误提示的阈值

12：void ConfigureLog::setLogModes(const std::vector<LogMode>& loggingModes) 									//设置日志模式
```
## 3:fileSystem
```
1:void mkdir(const std::string& directoryPath) 											//创建一个路径

2：bool exist(const std::string& directoryPath) 										//判断路径是否存在

3：bool isDirectory(const std::string& directoryPath)			 							//判断一个路径是否有效

4：std::string formatAsDirectory(const std::string& directoryPathString) 							//将路径中的\\替换成/

5：std::string getFileNameAndExtension(const std::string& fullPath) 								//返回文件的整个文件名(包含路径)

6：std::string getFileNameNoExtension(const std::string& fullPath) 								//返回不带扩展的文件名

7：std::string getFileExtension(const std::string& fullPath) 									//获取文件的扩展

8：std::string removeExtensionDot(const std::string& extension) 								//移去扩展里面的点

9：bool extensionIsDesired(const std::string& extension, const std::vector<std::string>& extensions) 				//判断文件的扩展名是否满足要求

10：std::vector<std::string> getFilesOnDirectory(const std::string& directoryPath, const std::vector<std::string>& extensions) //获取在指定目录地址上所以的文件

11： std::vector<std::string> getFilesOnDirectory(const std::string& directoryPath, const std::string& extension) 		// 获取在directoryPath目录上满足后缀为extension所有文件
```
## 4:flagsToOpenPose
```
1: OP_API ProducerType flagsToProducerType(const std::string& imageDirectory, const std::string& videoPath, const int webcamIndex) 	//确定帧的类型

2：PoseModel flagsToPoseModel(const std::string& poseModeString) 									//根据不同的模型返回对应的模型标志

3：ScaleMode flagsToScaleMode(const int keypointScale) 											//根据不同的keypointScale返回不同的ScaleMode

4:ProducerType flagsToProducerType(const std::string& imageDirectory, const std::string& videoPath, const int webcamIndex) 		//返回图片来源

5：std::shared_ptr<Producer> flagsToProducer(const std::string& imageDirectory, const std::string& videoPath, const int webcamIndex,
                                              const std::string& webcamResolution, const double webcamFps)  //如果图片来源于存储的图像和视频返回图像和视频地址，如果来源是Webcam，返回Webcam相关信息

6：std::vector<HeatMapType> flagsToHeatMaps(const bool heatMapsAddParts, const bool heatMapsAddBkg, const bool heatMapsAddPAFs) 	//返回heatMapTypes(HeatMapType::Parts + HeatMapType::Background + HeatMapType::PAFs)

7:RenderMode flagsToRenderMode(const int renderFlag, const int renderPoseFlag)								 //返回渲染模式：GPU,CPU或None
```
## 5:keypoint
```
1:float getDistance(const Array<float>& keypoints, const int person, const int elementA, const int elementB) 			           //获取某个人两个关键点之间的像素点距离

2：void averageKeypoints(Array<float>& keypointsA, const Array<float>& keypointsB, const int personA) 				           //利用keypointsB对keypointsA修正

3：void scaleKeypoints(Array<float>& keypoints, const float scale) 								            //调用4对keypoints缩放

4：void scaleKeypoints(Array<float>& keypoints, const float scaleX, const float scaleY) 						    //按照scaleX,scaleY对keypoints缩放

5：void scaleKeypoints(Array<float>& keypoints, const float scaleX, const float scaleY, const float offsetX, const float offsetY)	    //不仅对keypoints进行缩放，还加上一定偏移

6:void renderKeypointsCpu(Array<float>& frameArray, const Array<float>& keypoints, const std::vector<unsigned int>& pairs,
                            const std::vector<float> colors, const float thicknessCircleRatio, const float thicknessLineRatioWRTCircle,
                            const float threshold) 											     //利用CPU对关键点和关键点的连线渲染

7：Rectangle<float> getKeypointsRectangle(const Array<float>& keypoints, const int person, const int numberKeypoints, const float threshold) // 获取关键点的矩形区域

8：float getAverageScore(const Array<float>& keypoints, const int person) 									//获取某个人关键点的平均得分

9:float getKeypointsArea(const Array<float>& keypoints, const int person, const int numberKeypoints,
                           const float threshold)  												//返回关键点矩形区域的面积

10:float getKeypointsArea(const Array<float>& keypoints, const int person, const int numberKeypoints,
                           const float threshold)												 //获取关键点面积最大的人的指数
```
## 6:openCv
```
//处理和opencv参数的转换
1: void putTextOnCvMat(cv::Mat& cvMat, const std::string& textToDisplay, const Point<int>& position, const cv::Scalar& color, const bool normalizeWidth)            //将textToDisplay显示在cvMat的图像上

2：void floatPtrToUCharCvMat(cv::Mat& cvMat, const float* const floatImage, const Point<int>& resolutionSize, const int resolutionChannels) 		            //将floatImage数据转化成cvMat

3：void unrollArrayToUCharCvMat(cv::Mat& cvMatResult, const Array<float>& array) 									            //数组转化成矩阵

4：void uCharCvMatToFloatPtr(float* floatImage, const cv::Mat& cvImage, const bool normalize)								 	    //将图像矩阵转化成指针形式

5：double resizeGetScaleFactor(const Point<int>& initialSize, const Point<int>& targetSize) 									    //获取目标size到初始size的比例因子

6：cv::Mat resizeFixedAspectRatio(const cv::Mat& cvMat, const double scaleFactor, const Point<int>& targetSize, const int borderMode, const cv::Scalar& borderValue) //按照尺度因子将cvMat变化到目标矩阵
```
## 7:profiler
```
//该类处理记录文件的函数某一行执行时间和CPU使用情况
1:std::string getKey(const int line, const std::string& function, const std::string& file) 			//获取某条信息在文件函数的某一行以及线程id的信息

2：void printAveragedTimeMsCommon(const double timePast, const unsigned long long timeCounter, const int line, const std::string& function, const std::string& file) //将某个时刻某个文件下的某个函数的某一行信息记录到日志里

3：const std::string Profiler::timerInit(const int line, const std::string& function, const std::string& file) //给sProfilerTuple在key位置赋值

5：void Profiler::timerEnd(const std::string& key) 								//获取执行的时间给sProfilerTuple

6：void Profiler::printAveragedTimeMsOnIterationX(const std::string& key, const int line, const std::string& function, const std::string& file, const unsigned long long x) //打印在key所在index处运行时间等于x的元组

7：void Profiler::printAveragedTimeMsOnIterationX(const std::string& key, const int line, const std::string& function, const std::string& file, const unsigned long long x)//功能与6类似，只是将元组的第0,1位置0

8：void Profiler::profileGpuMemory(const int line, const std::string& function, const std::string& file) 	//记录GPU使用情况
```
## 8:string
```
//该类是处理字符串功能

1:std::string toFixedLengthString(const T number, const unsigned long long stringLength)		 //获取固定长度的字符串

2：std::vector<std::string> splitString(const std::string& stringToSplit, const std::string& delimiter) //分割字符串

3：std::string toLower(const std::string& string) 							//字符串转换成小写

4：std::string toUpper(const std::string& string) 							//字符串转化成大写
```
