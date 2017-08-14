# **fileStream模块函数释义**
***
## 1:defineTemplates
```
//定义WCocoJsonSaver,WFaceSaver,WHandSaver,WHeatMapSaver,WImageSaver,WKeypointJsonSaver,WPoseSaver,WVideoSaver模板类
DEFINE_TEMPLATE_DATUM(WCocoJsonSaver);
DEFINE_TEMPLATE_DATUM(WFaceSaver);
DEFINE_TEMPLATE_DATUM(WHandSaver);
DEFINE_TEMPLATE_DATUM(WHeatMapSaver);
DEFINE_TEMPLATE_DATUM(WImageSaver);
DEFINE_TEMPLATE_DATUM(WKeypointJsonSaver);
DEFINE_TEMPLATE_DATUM(WPoseSaver);
DEFINE_TEMPLATE_DATUM(WVideoSaver);
```
## 2:cocoJsonSaver
```
1:void CocoJsonSaver::record(const Array<float>& poseKeypoints, const unsigned long long imageId) //将poseKeypoints的位置和得分按一定文本格式输出到文件
```
## 3:fileSaver
```
1: std::string FileSaver::getNextFileName(const unsigned long long index) const //获取指数下一个文件的路径

2：std::string FileSaver::getNextFileName(const std::string& fileName) const    //获取文件名下一个文件的路径
```
## 4:fileStream
```
1:std::string dataFormatToString(const DataFormat format) 													//由不同的数据格式返回不同的格式名称

2：std::string getFullName(const std::string& fileNameNoExtension, const DataFormat format) 									//获取数据格式的全称

3：DataFormat stringToDataFormat(const std::string& dataFormat) 												//数据格式的字符串到数据格式的转换

4：void saveData(const std::vector<cv::Mat>& cvMats, const std::vector<std::string>& cvMatNames, const std::string& fileNameNoExtension, const DataFormat format) //将cvMat存储到指定路径和格式的文件下

5：void saveData(const cv::Mat& cvMat, const std::string cvMatName, const std::string& fileNameNoExtension, const DataFormat format) 				 //对单个矩阵数据存储到指定路径和格式的文件下

6：std::vector<cv::Mat> loadData(const std::vector<std::string>& cvMatNames, const std::string& fileNameNoExtension, const DataFormat format) 			//将指定路径和格式下的矩阵加载进来

7：cv::Mat loadData(const std::string& cvMatName, const std::string& fileNameNoExtension, const DataFormat format) 						//功能同6,只是加载进来的为单个矩阵

8：void saveKeypointsJson(const Array<float>& keypoints, const std::string& keypointName, const std::string& fileName, const bool humanReadable) 		//以jason格式保存关键点数据

9：void saveKeypointsJson(const std::vector<std::pair<Array<float>, std::string>>& keypointVector, const std::string& fileName, const bool humanReadable) 	//以jason格式保存关键点数据

10：void saveImage(const cv::Mat& cvMat, const std::string& fullFilePath, const std::vector<int>& openCvCompressionParams) 					//将图像矩阵的数据写到fullFilePath下

11：cv::Mat loadImage(const std::string& fullFilePath, const int openCvFlags) 											//从fullFilePath读取图像矩阵

12：std::vector<std::array<Rectangle<float>, 2>> loadHandDetectorTxt(const std::string& txtFilePath) 								//从txt文件中加载检测到的手部矩阵
```
## 5:heatMapSaver
```
1:void HeatMapSaver::saveHeatMaps(const std::vector<Array<float>>& heatMaps, const std::string& fileName) const //保存heatMaps到指定的文件夹
```
## 6:imageSaver
```
1:void ImageSaver::saveImages(const std::vector<cv::Mat>& cvOutputDatas, const std::string& fileName) const //保存图像数据
```
## 7:jsonOfstream
```
//该文件规定了输出到文件的格式
1:inline void comma() 			//往文件输入逗号

2：void objectOpen() 			//向文件里输入一个{

3：void objectClose() 			// 向文件里输入一个}

4：void arrayOpen() 			// 向文件里输入一个[

5：void arrayClose() 			// 向文件里输入一个]

6：void key(const std::string& string) //输出字符间的分隔符到文件

7：inline void plainText(const T& value) //将value值输出到文件

8: void enterAndTab(std::ofstream& ofstream, const bool humanReadable, const long long bracesCounter, const long long bracketsCounter) //向文件输出空格

9: void JsonOfstream::enter()		 //输出换行符和空格符
```
## 8:keypointJsonSaver
```
1: void KeypointJsonSaver::save(const std::vector<std::pair<Array<float>, std::string>>& keypointVector,
                                 const std::string& fileName, const bool humanReadable) const  //将手部关键点以jason格式保存下来
```
## 9:keypointSaver
```
1:void KeypointSaver::saveKeypoints(const std::vector<Array<float>>& keypointVector, const std::string& fileName, const std::string& keypointName) const //用规定的格式保存关键点
```
## 10:videoSaver
```
1:bool VideoSaver::isOpened() 					//判断视频是否打开

2：void VideoSaver::write(const std::vector<cv::Mat>& cvMats)   //将视频图像的矩阵写到mVideoWriters里面

3：void VideoSaver::write(const cv::Mat& cvMat) 		//将单个视频图像矩阵写到mVideoWriters里
```







