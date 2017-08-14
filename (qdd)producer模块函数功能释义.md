# **producer模块函数功能释义**
***
## 1:defineTemplates
```
//定义DatumProducer和WDatumProducer类
template class OP_API DatumProducer<DATUM_BASE_NO_PTR>;
template class OP_API WDatumProducer<DATUM_BASE, DATUM_BASE_NO_PTR>;
```
## 2:imageDirectoryReader
```
1:std::vector<std::string> getImagePathsOnDirectory(const std::string& imageDirectoryPath) //获取存储的图片的路径

2：std::string ImageDirectoryReader::getFrameName()					 //获取帧的名字

3：cv::Mat ImageDirectoryReader::getRawFrame() 						//加载图像作为帧输出

4：double ImageDirectoryReader::get(const int capProperty)				 //根据capProperty返回不同的帧属性

5：void ImageDirectoryReader::set(const int capProperty, const double value) 		//设置帧的不同属性
```
## 3:producer
```
1:void reset(unsigned int& numberEmptyFrames, bool& trackingFps)	 //将numberEmptyFrames和trackingFps重置为0

2：cv::Mat Producer::getFrame() 					//从图像中获取一帧

3： void Producer::setProducerFpsMode(const ProducerFpsMode fpsMode) 	//设置:帧率模式

4：double Producer::get(const ProducerProperty property) 		//返回帧的属性值

5：void Producer::set(const ProducerProperty property, double value) 	//对帧属性里某一个属性值设定

6：void Producer::checkFrameIntegrity(cv::Mat& frame) 			//对帧的完整性检测

7：void Producer::flipAndRotate(cv::Mat& frame) const			 //对帧图像旋转

8：void Producer::ifEndedResetOrRelease() 				//设置帧的停止或者反复播放

9：void Producer::keepDesiredFrameRate() 				//保持理想的帧率
```
## 4:videoCaptureReader
```
//处理视频中的帧的捕获
1:std::string VideoCaptureReader::getFrameName() 			  //获取帧名

2：cv::Mat VideoCaptureReader::getRawFrame()	 	                  //获取帧

3：void VideoCaptureReader::release() 			                   //视频停止

4：double VideoCaptureReader::get(const int capProperty) 		          //获取视频分辨率的宽高

5：void VideoCaptureReader::set(const int capProperty, const double value) //设置mVideoCapture的某一个属性值
```
## 5:videoReader
```
1:std::string VideoReader::getFrameName() 	                        //获取视频帧的名称

2：cv::Mat VideoReader::getRawFrame() 		                        //从mVideoCapture获取一帧图像
```
## 6:webcamReader
```
1:std::string WebcamReader::getFrameName() 		               //获取帧的名称

2：double WebcamReader::get(const int capProperty)		       // 返回帧的属性

3：void WebcamReader::set(const int capProperty, const double value)   //设置帧属性

4：cv::Mat WebcamReader::getRawFrame 				      // 获取一帧图像

5：void WebcamReader::bufferingThread() 			              //不断从视频里获取关键帧
```



