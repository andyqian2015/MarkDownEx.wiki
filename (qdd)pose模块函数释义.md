# **pose模块函数释义**
***
## 1:bodyPartConnectorBase
```
1：void connectBodyPartsCpu(Array<T>& poseKeypoints, const T* const heatMapPtr, const T* const peaksPtr, const PoseModel poseModel,
                             const Point<int>& heatMapSize, const int maxPeaks, const int interMinAboveThreshold,
                             const T interThreshold, const int minSubsetCnt, const T minSubsetScore, const T scaleFactor)  //获取到poseKeypoints的值

```
## 2:bodyPartConnectorCaffe
```
1:void BodyPartConnectorCaffe<T>::LayerSetUp(const std::vector<caffe::Blob<T>*>& bottom, const std::vector<caffe::Blob<T>*>& top) //当top的size不为1，botton的size不为2时，程序提示错误

2：void BodyPartConnectorCaffe<T>::Reshape(const std::vector<caffe::Blob<T>*>& bottom, const std::vector<caffe::Blob<T>*>& top)  // 获取mTopSize，mHeatMapsSize和mPeaksSize的值

3：void BodyPartConnectorCaffe<T>::setPoseModel(const PoseModel poseModel) 							//设置运行的caffeModel

4:void BodyPartConnectorCaffe<T>::setInterMinAboveThreshold(const int interMinAboveThreshold) 					//设置mInterMinAboveThreshold

5：void BodyPartConnectorCaffe<T>::setInterThreshold(const T interThreshold) 							//设置mInterThreshold

6：void BodyPartConnectorCaffe<T>::setMinSubsetCnt(const int minSubsetCnt) 							//设置mMinSubsetCnt

7：void BodyPartConnectorCaffe<T>::setMinSubsetScore(const T minSubsetScore) 							//设置mMinSubsetScore

8：void BodyPartConnectorCaffe<T>::setScaleNetToOutput(const T scaleNetToOutput)						 //设置mScaleNetToOutput

9：void BodyPartConnectorCaffe<T>::Forward_cpu(const std::vector<caffe::Blob<T>*>& bottom, Array<T>& poseKeypoints) 		//获取姿态关键点poseKeypoints的值

10：void BodyPartConnectorCaffe<T>::Forward_gpu(const std::vector<caffe::Blob<T>*>& bottom, const std::vector<caffe::Blob<T>*>& top, Array<T>& poseKeypoints) 			//获取姿态关键点poseKeypoints的值,但是connectBodyPartsGpu未实现

11：void BodyPartConnectorCaffe<T>::Backward_cpu(const std::vector<caffe::Blob<T>*>& top, const std::vector<bool>& propagate_down, const std::vector<caffe::Blob<T>*>& bottom) //函数里未使用的参数不报错(反馈网络未使用)

12：void BodyPartConnectorCaffe<T>::Backward_gpu(const std::vector<caffe::Blob<T>*>& top, const std::vector<bool>& propagate_down, const std::vector<caffe::Blob<T>*>& bottom) //函数里参数未使用不报错(反馈网络未使用)
```
## 3:bodyPartConnecttoBasecu
```
1：void connectBodyPartsGpu(Array<T>& poseKeypoints, T* posePtr, const T* const heatMapPtr, const T* const peaksPtr, const PoseModel poseModel, const Point<int>& heatMapSize,
                             const int maxPeaks, const int interMinAboveThreshold, const T interThreshold, const int minSubsetCnt, const T minSubsetScore, const T scaleFactor) //当函数里的参数未使用时，不提示错误
```
## 4:defineTemplates
```
//定义WPoseExtractor和WPoseRenderer的模板类
 DEFINE_TEMPLATE_DATUM(WPoseExtractor)
 DEFINE_TEMPLATE_DATUM(WPoseRenderer) 
```
## 5:poseExtractor
```
1:bool heatMapTypesHas(const std::vector<HeatMapType>& heatMapTypes, const HeatMapType heatMapType) 		//在heatMapTypes里有heatMapType时，返回true，否则返回false

2:int getNumberHeatMapChannels(const std::vector<HeatMapType>& heatMapTypes, const PoseModel poseModel) 	//获取numberHeatMapChannels数目

3：PoseExtractor::PoseExtractor(const Point<int>& netOutputSize, const Point<int>& outputSize, const PoseModel poseModel,
                                 const std::vector<HeatMapType>& heatMapTypes, const ScaleMode heatMapScale)  //设置mProperties的NMSThreshold，ConnectInterMinAboveThreshold，ConnectInterThreshold，ConnectMinSubsetCnt和ConnectMinSubsetScore的值

4：void PoseExtractor::initializationOnThread() 								//初始化深度网络

5：Array<float> PoseExtractor::getHeatMaps() const								 //获取poseHeatMaps的数据

6：Array<float> PoseExtractor::getPoseKeypoints() const 							//获取姿态关键点

7：float PoseExtractor::getScaleNetToOutput() const 								//获取mScaleNetToOutput

8：double PoseExtractor::get(const PoseProperty property) const 						//获取在property的属性值

9：void PoseExtractor::set(const PoseProperty property, const double value) 					//设置在property处的属性值

10：void PoseExtractor::increase(const PoseProperty property, const double value) 				//增加在property处的属性值value

11:void PoseExtractor::checkThread() const 									//如果当前线程不等于mThreadId，系统提示错误
```
## 6:poseExtractorCaffe
```
1：void PoseExtractorCaffe::netInitializationOnThread() 		//设定spResizeAndMergeCaffe,spNmsCaffe,spBodyPartConnectorCaffe的mtopsize和mbottonSize的值

2：void PoseExtractorCaffe::forwardPass(const Array<float>& inputNetData, const Point<int>& inputDataSize, const std::vector<float>& scaleRatios) //获取mPoseKeypoints的值

3：const float* PoseExtractorCaffe::getHeatMapCpuConstPtr() const 	//返回spHeatMapsBlob->cpu_data()数据

4：const float* PoseExtractorCaffe::getHeatMapGpuConstPtr() const 	//返回spHeatMapsBlob->gpu_data()数据

5:const float* PoseExtractorCaffe::getPoseGpuConstPtr() const 		//返回spPoseBlob->gpu_data()数据
```
## 7:poseParameters
```
1:unsigned int poseBodyPartMapStringToKey(const PoseModel poseModel, const std::vector<std::string>& strings)   //由bodyPart的字符串得到对应的指数值

2：unsigned int poseBodyPartMapStringToKey(const PoseModel poseModel, const std::string& string) 		//功能同上

3：const std::map<unsigned int, std::string>& getPoseBodyPartMapping(const PoseModel poseModel) 		//获取指数和bodypart字符的对应关系
```
## 8:poseRenderer
```
//poseRenderer继承Render
1:std::map<unsigned int, std::string> createPartToName(const PoseModel poseModel) 	//创建一个ske的名字间的映射

2:void initializationOnThread() 							//给pGpuPose，给spGpuMemoryPtr分配指定大小的空间

3：bool PoseRenderer::getBlendOriginalFrame() const					 //获取mBlendOriginalFrame

4：bool PoseRenderer::getShowGooglyEyes() const 					//返回mShowGooglyEyes

5: std::pair<int, std::string> PoseRenderer::renderPose(Array<float>& outputData, const Array<float>& poseKeypoints,
                                                         const float scaleNetToOutput) //对keyPoints进行渲染
6：std::pair<int, std::string> PoseRenderer::renderPoseCpu(Array<float>& outputData, const Array<float>& poseKeypoints,
                                                            const float scaleNetToOutput) //利用cpu对poseKeypoints进行渲染

7：std::pair<int, std::string> PoseRenderer::renderPoseGpu(Array<float>& outputData, const Array<float>& poseKeypoints,
                                                            const float scaleNetToOutput) //利用Gpu对poseKeypoints进行渲染
```
## 9:renderPose
```
1: void renderPoseKeypointsCpu(Array<float>& frameArray, const Array<float>& poseKeypoints, const PoseModel poseModel,
                                const float renderThreshold, const bool blendOriginalFrame) //对poseKeypoints以及limb和前景图像进行渲染，调用了utilities里面的keypoint进行渲染
```
## 10:renderPosecu
```
1:inline __device__ void getColorHeatMap(float* colorPtr, float v, const float vmin, const float vmax) 						 //对colorPtr赋值

2:inline __device__ void getColorAffinity(float3& colorPtr, float v, const float vmin, const float vmax)					  //对colorPtr赋值

3：inline __device__ void getColorXYAffinity(float3& colorPtr, const float x, const float y) 							  //对colorPtr赋值

4： __global__ void renderPoseCoco(float* targetPtr, const int targetWidth, const int targetHeight, const float* const posePtr,
                                   const int numberPeople, const float threshold, const bool googlyEyes, const bool blendOriginalFrame,
                                   const float alphaColorToAdd) 										   //渲染Coco模型

5：__global__ void renderPoseBody22(float* targetPtr, const int targetWidth, const int targetHeight, const float* const posePtr,
                                     const int numberPeople, const float threshold, const bool googlyEyes, const bool blendOriginalFrame,
                                     const float alphaColorToAdd) 										    //渲染22ske的模型

6：__global__ void renderPoseMpi29Parts(float* targetPtr, const int targetWidth, const int targetHeight, const float* const posePtr,
                                         const int numberPeople, const float threshold, const bool blendOriginalFrame, const float alphaColorToAdd) //渲染Mpi29Parts模型

7： __global__ void renderBodyPartHeatMaps(float* targetPtr, const int targetWidth, const int targetHeight, const float* const heatMapPtr, const int widthHeatMap,
                                            const int heightHeatMap, const float scaleToKeepRatio, const int numberBodyParts, const float alphaColorToAdd) //渲染BodyPartHeatMaps

8： __global__ void renderBodyPartHeatMap(float* targetPtr, const int targetWidth, const int targetHeight, const float* const heatMapPtr, const int widthHeatMap,
                                          const int heightHeatMap, const float scaleToKeepRatio, const int part, const int numberBodyParts, const float alphaColorToAdd) //功能同上

9：__global__ void renderPartAffinities(float* targetPtr, const int targetWidth, const int targetHeight, const float* const heatMapPtr, const int widthHeatMap,
                                         const int heightHeatMap, const float scaleToKeepRatio, const int partsToRender, const int initPart, const float alphaColorToAdd) //渲染limb

10:inline void checkAlpha(const float alphaColorToAdd)												 //检查alphaColorToAdd是否在0 1之间

11:inline void renderPosePAFGpuAux(float* framePtr, const PoseModel poseModel, const Point<int>& frameSize,
                                    const float* const heatMapPtr, const Point<int>& heatMapSize, const float scaleToKeepRatio,
                                    const int part, const int partsToRender, const float alphaBlending)                                          //渲染limb

12：void renderPoseKeypointsGpu(float* framePtr, const PoseModel poseModel, const int numberPeople,
                                const Point<int>& frameSize, const float* const posePtr, const float renderThreshold,
                                const bool googlyEyes, const bool blendOriginalFrame, const float alphaBlending) 				//在GPU上渲染keypoints

13:void renderPoseHeatMapGpu(float* framePtr, const PoseModel poseModel, const Point<int>& frameSize, const float* const heatMapPtr,
                              const Point<int>& heatMapSize, const float scaleToKeepRatio, const int part, const float alphaBlending) 		//在GPU上渲染HeatMap

14:void renderPoseHeatMapsGpu(float* framePtr, const PoseModel poseModel, const Point<int>& frameSize, const float* const heatMapPtr,
                               const Point<int>& heatMapSize, const float scaleToKeepRatio, const float alphaBlending) 				//功能同13

15：void renderPosePAFGpu(float* framePtr, const PoseModel poseModel, const Point<int>& frameSize, const float* const heatMapPtr,
                          const Point<int>& heatMapSize, const float scaleToKeepRatio, const int part, const float alphaBlending) 		// 渲染limb

16：void renderPosePAFsGpu(float* framePtr, const PoseModel poseModel, const Point<int>& frameSize, const float* const heatMapPtr,
                           const Point<int>& heatMapSize, const float scaleToKeepRatio, const float alphaBlending) 				//功能同15
```

