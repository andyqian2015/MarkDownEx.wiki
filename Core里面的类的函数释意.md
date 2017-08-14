#***Core文件夹里类的函数功能释意***
***
## 1：Array
```
1:explicit Array(const int size)     						//构建一个size大小的Array

2:explicit Array(const std::vector<int>& sizes = {}) 				//用vector容器构建一个Array,比如sizes = {3,5,2}等价于 new T[3*5*2]

3:Array(const int size, const T value) 						//构建一个size尺寸的数组，数组每个值默认为value

4:Array(const std::vector<int>& sizes, const T value) 				//利用类似2构建数组，只是每个值默认为value

5:Array<T>(const Array<T>& array) 						//利用array构建数组

6：Array<T>& operator=(const Array<T>& array) 					//复制数组

7：Array<T>(Array<T>&& array) 							//复制array数组内容，将array数组内存释放掉

8：Array<T>& operator=(Array<T>&& array) 					        //类似于5，复制array数组中的内容

9：Array<T> clone() const 							//复制数组数据，即使复制的数据更改了，原始数据内容不会更改

10：void reset(const int size) 							//为数组分配制定大小的空间，类似于1

11：void reset(const std::vector<int>& sizes = {}) 				//功能类似于2

12：void reset(const int size, const T value) 					//功能类似于3

13：void reset(const std::vector<int>& sizes, const T value) 			//功能类似于4

14：void setFrom(const cv::Mat& cvMat) 						//将矩阵的值赋给Array

15:void setTo(const T value)   							//将制定寄存器分配值value

16:int Array<T>::getSize(const int index) const 				//获取一个msize[index]大小的vector  

17:inline size_t getVolume() const 						//获取分配元素的总数

18：size_t Array<T>::getVolume(const int indexA, const int indexB) const 	//返回在indexA和indexB之间的元素总数

19：const cv::Mat& getConstCvMat() const 					//返回一个cv::Mat，该矩阵值不可更改

20：cv::Mat& Array<T>::getCvMat() 						// 类似于19，但返回的矩阵可更改

21：const std::string Array<T>::toString() const 				//用字符串形式返回整个数组数据

22：int getIndex(const std::vector<int>& indexes) const			 //将多维指数转化成等价的一维指数

23：int Array<T>::getIndexAndCheck(const std::vector<int>& indexes) const	 //类似于函数22，但是indexes的size必须和mSize大小一致

24：void Array<T>::setCvMatFromSharedPtr() 				//设置一个矩阵，使得他指向boost::shared_ptr指针指向的数据

25： T& commonAt(const int index) const 					//返回一个数据在index位置的不可修改的指针
```
## 2：cvMatToOpInput
```
1:std::pair<Array<float>, std::vector<float>> CvMatToOpInput::format(const cv::Mat& cvInputData) const     //获取每一个输入图像矩阵数据的和输入分辨率,并将矩阵按比例变换后输出
```
## 3：cvMatToOpOutput
```
std::tuple<double, Array<float>> CvMatToOpOutput::format(const cv::Mat& cvInputData) const  //获取每一个输入图像矩阵数据和输出分辨率的比例,并将矩阵按比例变换后输出
```
## 4：datum
```
1：Datum& Datum::operator=(const Datum& datum) 	//复制一个datum数据

2：Datum::Datum(Datum&& datum) 			//将当前的Datum和datum数据交换

3：Datum& Datum::operator=(Datum&& datum) 	//函数作用同2

4:Datum Datum::clone() 				//将当前的Datum数据clone一份
```
## 5：defineTemplates
```
//定义WCvMatToOpInput,WCvMatToOpOutput,WKeypointScaler,WOpOutputToCvMat的模板类  
DEFINE_TEMPLATE_DATUM(WCvMatToOpInput);
DEFINE_TEMPLATE_DATUM(WCvMatToOpOutput);
DEFINE_TEMPLATE_DATUM(WKeypointScaler);
DEFINE_TEMPLATE_DATUM(WOpOutputToCvMat);
```
## 6：keypointScaler
```
void scale(Array<float>& arrayToScale, const float scaleInputToOutput, const float scaleNetToOutput, const Point<int>& producerSize) const                                    //将arrayToScale按mScaleMode放缩到某个区间

void KeypointScaler::scale(std::vector<Array<float>>& arrayToScalesToScale, const float scaleInputToOutput, const float scaleNetToOutput, const Point<int>& producerSize) const // 函数功能同1
```
## 7：maximumBase
```
void maximumCpu(T* targetPtr, int* kernelPtr, const T* const sourcePtr, const std::array<int, 4>& targetSize, const std::array<int, 4>& sourceSize) //当这几个参数未使用时，不报错

//定义两个模板函数
template void maximumCpu(float* targetPtr, int* kernelPtr, const float* const sourcePtr, const std::array<int, 4>& targetSize, const std::array<int, 4>& sourceSize);
template void maximumCpu(double* targetPtr, int* kernelPtr, const double* const sourcePtr, const std::array<int, 4>& targetSize, const std::array<int, 4>& sourceSize);
```
## 8：maximumBasecu
```
__global__ void fillTargetPtrPart(T* targetPtrOffsetted, const T* sourcePtrOffsetted, const int sourceIndex, const int x, const int y) 	//利用x,y和sourcePtrOffsetted对targetptrOffsetted赋值

void maximumGpu(T* targetPtr, const T* const sourcePtr, const std::array<int, 4>& targetSize, const std::array<int, 4>& sourceSize) 	//获取targetPtr在某个偏移地址上的值
```
## 9：maximumCaffe
```
该类主要继承于Caffe::layer的实现，从而使得caffe的使用者能够方便使用
1：void MaximumCaffe<T>::LayerSetUp(const std::vector<caffe::Blob<T>*>& bottom, const std::vector<caffe::Blob<T>*>& top) 					//判断如果botton和top的size不为1,则抛出异常

2：void MaximumCaffe<T>::Reshape(const std::vector<caffe::Blob<T>*>& bottom, const std::vector<caffe::Blob<T>*>& top) 						//给mTopSize和mBottomSize赋值

3：void MaximumCaffe<T>::Forward_cpu(const std::vector<caffe::Blob<T>*>& bottom, const std::vector<caffe::Blob<T>*>& top) 					//获取mutable_cpu_data()的值

4：void MaximumCaffe<T>::Forward_gpu(const std::vector<caffe::Blob<T>*>& bottom, const std::vector<caffe::Blob<T>*>& top) 					//功能:3，只是入口为gpu

5:void MaximumCaffe<T>::Backward_cpu(const std::vector<caffe::Blob<T>*>& top, const std::vector<bool>& propagate_down, const std::vector<caffe::Blob<T>*>& bottom) //如果参数top，propagate_down和bottom未使用不报错

6：void MaximumCaffe<T>::Backward_gpu(const std::vector<caffe::Blob<T>*>& top, const std::vector<bool>& propagate_down, const std::vector<caffe::Blob<T>*>& bottom)//功能同5
```
## 10：netCaffe
```
1：void NetCaffe::initializationOnThread()				 //初始化upCaffeNet(test net)  net:设置为GPU模式，网络为测试网络，模型与训练时模型一致

2：float* NetCaffe::getInputDataCpuPtr() const 				//获取测试网络层botton的cpu_data数据

3：float* NetCaffe::getInputDataGpuPtr() const 				//功能与2类似，只是获取的是gpu_data数据

4：void NetCaffe::forwardPass(const float* const inputData) const 	//将帧数据拷贝到GPU寄存器上，运行深度网络的前向路径

5：boost::shared_ptr<caffe::Blob<float>> NetCaffe::getOutputBlob() const //返回spOutputBlob
```
## 11：nmsBase
```
1：void nmsCpu(T* targetPtr, int* kernelPtr, const T* const sourcePtr, const T threshold, const std::array<int, 4>& targetSize, const std::array<int, 4>& sourceSize) //该函数未实现
```
## 12：nmsBasecu
```
1：_global__ void nmsRegisterKernel(int* kernelPtr, const T* const sourcePtr, const int w, const int h, const T threshold) //得到某个index处的kernelPtr的值，满足在阈值范围内或在图像范围内为1，不在阈值范围内为0

2：__global__ void writeResultKernel(T* output, const int length, const int* const kernelPtr, const T* const sourcePtr, const int width, const int height, const int maxPeaks) //给output里的元素赋值

3： void nmsGpu(T* targetPtr, int* kernelPtr, const T* const sourcePtr, const T threshold, const std::array<int, 4>& targetSize, const std::array<int, 4>& sourceSize)//通过调用writeResultKernel给targetPtr的元素赋值 
```
## 13：nmsCaffe
```
该类的功能与maximumCaffe类似
1：void NmsCaffe<T>::LayerSetUp(const std::vector<caffe::Blob<T>*>& bottom, const std::vector<caffe::Blob<T>*>& top) 		      //如果botton和top的size不为1,系统报错

2：void NmsCaffe<T>::Reshape(const std::vector<caffe::Blob<T>*>& bottom, const std::vector<caffe::Blob<T>*>& top, const int maxPeaks) //获取topBlob和bottomBlob的值，利用这两个值给mTopSize和mBottonSize赋值

3：void NmsCaffe<T>::setThreshold(const T threshold) 										     //设置阈值

4：void NmsCaffe<T>::Forward_cpu(const std::vector<caffe::Blob<T>*>& bottom, const std::vector<caffe::Blob<T>*>& top)  //给top.at(0)->mutable_cpu_data()和mKernelBlob.mutable_cpu_data()元素赋值

5： void NmsCaffe<T>::Forward_gpu(const std::vector<caffe::Blob<T>*>& bottom, const std::vector<caffe::Blob<T>*>& top) //功能与4完全一样，只是通过gpu调用

6：void NmsCaffe<T>::Backward_cpu(const std::vector<caffe::Blob<T>*>& top, const std::vector<bool>& propagate_down, const std::vector<caffe::Blob<T>*>& bottom) //当参数里的变量未调用时，不报错

7：void NmsCaffe<T>::Backward_gpu(const std::vector<caffe::Blob<T>*>& top, const std::vector<bool>& propagate_down, const std::vector<caffe::Blob<T>*>& bottom) //功能与6类似
```
## 14：opOutputToCvMat
```
1:explicit OpOutputToCvMat(const Point<int>& outputResolution)  //构造函数，对mOutputResolution赋初值

2：cv::Mat formatToCvMat(const Array<float>& outputData) const //将outputData数组转化成cvMat的形式返回
```
## 15：point
```
1：Point<T>::Point(const T x_, const T y_) 		//构造一个(x_,y_)的点

2：Point<T>(const Point<T>& point) 			//利用point构造一个点

3：Point<T>& operator=(const Point<T>& point) 		//将point赋值给目标点

4：Point<T>(Point<T>&& point) 				//功能同3，只是赋值后poin的内存空间释放掉

5：Point<T>& operator=(Point<T>&& point) 		//功能同4

6：inline T area() const 				//计算point.x *point.y

7:std::string toString() const 				//返回点数据的字符串，格式为`[x, y]`

8：inline bool operator<(const Point<T>& point) const 	//利用两个点的area比较大小

9：Point<T>& Point<T>::operator+=(const Point<T>& point) //两个点相加
```
# 16：rectangle
```
1:Rectangle<T>::Rectangle(const T x_, const T y_, const T width_, const T height_) 	//构造函数，对矩形区域赋初值

2：Rectangle<T>::Rectangle(const Rectangle<T>& rectangle)			 	//功能同1

3：Rectangle<T>& Rectangle<T>::operator=(const Rectangle<T>& rectangle)			//功能同2

4：Rectangle<T>(Rectangle<T>&& rectangle) 						//对矩形区域复制，只是rectangle的内存空间释放掉

5：Rectangle<T>& operator=(Rectangle<T>&& rectangle) 					//功能同4

6：Point<T> Rectangle<T>::center() const 						//获取矩形中心

7：Point<T> Rectangle<T>::bottomRight() const 						//获取矩形右下角的坐标

8：void Rectangle<T>::recenter(const T newWidth, const T newHeight) 			//利用给的宽高，重置矩形中心

9：std::string Rectangle<T>::toString() const 						//将矩形的[x,y,width,height]转化成字符串形式

10： Rectangle<T>& Rectangle<T>::operator*=(const T value) 				//数据成员矩阵的[x,y,width,height]每一元素乘value，并将其返回

11:Rectangle<T> Rectangle<T>::operator*(const T value) const 				//返回一个矩阵，矩阵的[x,y,width,height]每一元素乘value

12：Rectangle<T>& operator/=(const T value) 						//与10类似，只是运算变为除法

13：Rectangle<T> operator/(const T value) const						 //功能与11类似，只是运算变为除法
```
## 17：renderer
```
1:Renderer::Renderer(const unsigned long long volume, const float alphaKeypoint, const float alphaHeatMap,
                       const unsigned int elementToRender, const unsigned int numberElementsToRender) //成员变量赋初值

2：void Renderer::initializationOnThread() 							     //在显存上开辟一个mVolume * sizeof(float)大小的空间，cudaMalloc在显存上获得的数组首地址赋值给device_data

3：void Renderer::increaseElementToRender(const int increment)                                      //对下一个元素进行渲染((*spElementToRender)当前渲染元素的值，(*spNumberElementsToRender)总的需要渲染的元素)

4：void Renderer::setElementToRender(const int elementToRender) 				   //设置当前要渲染的元素

5：std::tuple<std::shared_ptr<float*>, std::shared_ptr<bool>, std::shared_ptr<std::atomic<unsigned int>>,
               std::shared_ptr<const unsigned int>> Renderer::getSharedParameters()                 //获取要渲染的元素在GPU的地址

6：void Renderer::setSharedParametersAndIfLast(const std::tuple<std::shared_ptr<float*>, std::shared_ptr<bool>,
                                                                 std::shared_ptr<std::atomic<unsigned int>>,
                                                                 std::shared_ptr<const unsigned int>>& tuple, const bool isLast) //设置要渲染的元素在GPU的地址

7：float Renderer::getAlphaKeypoint() const 							//返回mAlphaKeypoint

8：void Renderer::setAlphaKeypoint(const float alphaKeypoint) 					//设置alphaKeypoint

9：float Renderer::getAlphaHeatMap() const  							//返回mAlphaHeatMap

10：void Renderer::setAlphaHeatMap(const float alphaHeatMap) 					//设置返回mAlphaHeatMap

11： void Renderer::cpuToGpuMemoryIfNotCopiedYet(const float* const cpuMemory) 			//CPU向GPU内存进行拷贝

12：void Renderer::gpuToCpuMemoryIfLastRenderer(float* cpuMemory) 				//将spGpuMemoryPtr数据向CPU拷贝
```
## 18：resizeAndMergeBase
```
1：void resizeAndMergeCpu(T* targetPtr, const T* const sourcePtr, const std::array<int, 4>& targetSize,
                           const std::array<int, 4>& sourceSize, const std::vector<T>& scaleRatios) //当函数里的参数未定义时，不提示错误,该函数未实现
```
## 19：resizeAndMergeBasecu
```
1:  __global__ void resizeKernel(T* targetPtr, const T* const sourcePtr, const int sourceWidth, const int sourceHeight, const int targetWidth,
                                 const int targetHeight) 										//获取targetPtr在TargetWidth和targetHeight上某个像素点的值

2：__global__ void resizeKernelAndMerge(T* targetPtr, const T* const sourcePtr, const int sourceNumOffset, const int num, const T* scaleRatios,
                                         const int sourceWidth, const int sourceHeight, const int targetWidth, const int targetHeight) //获取targetPtr在TargetWidth和targetHeight上某个像素点的值

3：void resizeAndMergeGpu(T* targetPtr, const T* const sourcePtr, const std::array<int, 4>& targetSize,
                           const std::array<int, 4>& sourceSize, const std::vector<T>& scaleRatios) 					//获取从TargetPtr地址开始的数据的值
```
## 20：resizeAndMergeCaffe
```
1:void ResizeAndMergeCaffe<T>::LayerSetUp(const std::vector<caffe::Blob<T>*>& bottom, const std::vector<caffe::Blob<T>*>& top) //如果top的size不为1，botton的size不为2,提示错误

2：void ResizeAndMergeCaffe<T>::Reshape(const std::vector<caffe::Blob<T>*>& bottom, const std::vector<caffe::Blob<T>*>& top,
                                         const float factor, const bool mergeFirstDimension)  					//获取mTopSize和mBottonSize的值

3：void ResizeAndMergeCaffe<T>::setScaleRatios(const std::vector<T>& scaleRatios) 						//设置mScaleRatios的值

4：void ResizeAndMergeCaffe<T>::Forward_cpu(const std::vector<caffe::Blob<T>*>& bottom, const std::vector<caffe::Blob<T>*>& top) //获取top.at(0)->mutable_cpu_data()的值，未实现

5：void ResizeAndMergeCaffe<T>::Forward_gpu(const std::vector<caffe::Blob<T>*>& bottom, const std::vector<caffe::Blob<T>*>& top) //获取top.at(0)->mutable_gpu_data()的值

6：void ResizeAndMergeCaffe<T>::Backward_cpu(const std::vector<caffe::Blob<T>*>& top, const std::vector<bool>& propagate_down,
                                              const std::vector<caffe::Blob<T>*>& bottom) 					//函数参数未使用时，不报异常

7：oid ResizeAndMergeCaffe<T>::Backward_gpu(const std::vector<caffe::Blob<T>*>& top, const std::vector<bool>& propagate_down,
                                              const std::vector<caffe::Blob<T>*>& bottom)					 //函数参数未使用时，不报异常
```
## 21：关键数据的结构
```
struct OP_API Datum
    {
        // -------------------------------------------------- ID parameters -------------------------------------------------- //
        unsigned long long id;  	//用于排序

        std::string name;      		//用于将图像保存到disk

        // -------------------------------------------------- Input image and rendered version parameters -------------------------------------------------- //
      
        cv::Mat cvInputData;  		//要被处理的图像，size:(input_width x input_height) x 3 channels
        Array<float> inputNetData; 	//要被处理的图像，按net input resolution重置了size,Size: #scales x 3 x input_net_height x input_net_width,当scale大于1时，从右下角填充

        Array<float> outputData; 	// 渲染图像，为inputNetData和pose/body part(s) heatmap/PAF(s)的混合，size:3 x output_net_height x output_net_width

        cv::Mat cvOutputData; 		//渲染图像，按照输出分辨率进行了放缩  Size: (output_height x output_width) x 3 channels

        // -------------------------------------------------- Resulting Array<float> data parameters -------------------------------------------------- //
        Array<float> poseKeypoints; 	//每个人在图像中的Body Pose(x,y,score)，Size: #people x #body parts (e.g. 18 for COCO or 15 for MPI) x 3 ((x,y) coordinates + score)


        Array<float> poseHeatMaps; //Body pose heatmaps (body parts, background and/or PAFs)，#heatmaps = #body parts (if enabled) + 1 (if background enabled) + 2 x #PAFs (if enabled)，Size: #heatmaps  
                                     xoutput_net_height x output_net_width 

        std::vector<Rectangle<float>> faceRectangles; 	//检测每一个人的脸部矩阵，Size: #people

        Array<float> faceKeypoints; 			//和poseKeypoints有相同的分辨率；Size: #people x #face parts (70) x 3 ((x,y) coordinates + score)

        std::vector<std::array<Rectangle<float>, 2>> handRectangles; //每个人的手部(左右手)检测 和cvInputData.size()一致，Size: #people

        std::array<Array<float>, 2> handKeypoints; 	//handKeypoints[0] corresponds to left hands, and handKeypoints[1] to right ones，ize: #people x #hand parts (21) x 3 ((x,y) coordinates + score)

        // -------------------------------------------------- Other parameters -------------------------------------------------- //
        float scaleInputToOutput; //input Datum::cvInputData and the output Datum::cvOutputData的比例

        float scaleNetToOutput; //net output and the final output Datum::cvOutputData的比例

        std::vector<float> scaleRatios; 		//各种尺度率，用于重置不同的尺度

        std::pair<int, std::string> elementRendered; 	//渲染元素的映射
```














