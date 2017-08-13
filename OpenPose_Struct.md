# **OpenPose_Struct**
```
└── openpose
    ├── core  //基本数据结构和网络层定义
    │   ├── array.cpp  			//对数组以及功能定义
    │   ├── cvMatToOpInput.cpp  	//定义输入data矩阵和inputResolution比例,并将data按比例缩放后输出
    │   ├── cvMatToOpOutput.cpp 	//计算输入cvdata矩阵数据和outputResolution比例，并将data按比例缩放后输出
    │   ├── datum.cpp           	//定义datum数据结构及其拷贝功能，Datum为线程之间的基本信息，包含了worker和thread交换的所有参数
    │   ├── defineTemplates.cpp 	//定义WCvMatToOpInput，WCvMatToOpOutput，WKeypointScaler，WOpOutputToCvMat类模板
    │   ├── keypointScaler.cpp  	//将点按照规定的尺度(InputResolution,NetOutputResolution,[0,1],[-1,1]进行缩放)
    │   ├── maximumBase.cpp     	//该函数功能暂未实现
    │   ├── maximumBase.cu      	//为maximumCaffe类继承获取top的GPU数据
    │   ├── maximumCaffe.cpp    	//该类继承于Caffe::layer的实现，方便caffe使用者使用，调用Forward_gpu或者Forward_cpu获取gpu或者cpu数据
    │   ├── netCaffe.cpp       		//定义初始化测试网络，运行深度前向网络
    │   ├── nmsBase.cpp       		//该函数功能暂未实现
    │   ├── nmsBase.cu        		//为maximumCaffe类继承获取top的GPU数据
    │   ├── nmsCaffe.cpp      		//该类继承于Caffe::layer的实现，方便caffe使用者使用，调用Forward_gpu或者Forward_cpu获取gpu或者cpu数据
    │   
    │   ├── opOutputToCvMat.cpp         //将输出数据向cvMat转化
    │   ├── point.cpp 			//定义点的结构和运算
    │   ├── rectangle.cpp 		//定义了矩形的结构和运算
    │   ├── renderer.cpp  		// 设置渲染的参数，是渲染的基类，供其他的渲染类(handrender,poserender,faceRender继承)
    │   ├── resizeAndMergeBase.cpp 	 //该函数功能暂未实现
    │   ├── resizeAndMergeBase.cu  	 //获取以targetPtr指针为基指针加上偏移地址的值为resizeAndMergeCaffe类服务
    │   └── resizeAndMergeCaffe.cpp 	//调用Forward_cpu获取cpu_data或者Forward_gpu获取gpu_data
    ├── face //检测脸部关键点，并将关键点坐标绘制出来
    │   ├── defineTemplates.cpp 	//创建WFaceDetector,WFaceExtractor,WFaceRenderer的模板类
    │   ├── faceDetector.cpp 		//获取图像中所有人的脸部关键点的矩形区域
    │   ├── faceExtractor.cpp 		//获取脸部的关键点
    │   ├── faceRenderer.cpp 		// 对脸部关键点渲染
    │   ├── renderFace.cpp  		//对脸部关键点渲染，为faceRenderer调用的功能型函数(renderFaceKeypointsCpu)
    │   └── renderFace.cu  		//对脸部关键点渲染，为faceRenderer调用的功能型函数(renderFaceKeypointsGpu)
    ├── filestream //保存和加载JSON,XML,PNG,JPG等格式的图像数据
    │   ├── cocoJsonSaver.cpp 		//poseKeypoints的位置和得分按jason格式输出到文件
    │   ├── defineTemplates.cpp 	//定义WCocoJsonSaver,WFaceSaver,WHandSaver,WHeatMapSaver,WImageSaver,WKeypointJsonSaver,WPoseSaver,WVideoSaver的模板
    │   ├── fileSaver.cpp  		// 获取要保存的文件的路径
    │   ├── fileStream.cpp 		//将数据以指定格式存储在指定的路径下，从指定路径下提取数据
    │   ├── heatMapSaver.cpp 		// 保存heatMap
    │   ├── imageSaver.cpp 		//保存图像数据
    │   ├── jsonOfstream.cpp 		//定义对文件的系列操作
    │   ├── keypointJsonSaver.cpp 	//用jason格式保存关键点数据
    │   ├── keypointSaver.cpp   	//用指定的格式保存关键点
    │   └── videoSaver.cpp     		//将视频数据写到文件里
    ├── gui //将图像显示在界面上
    │   ├── defineTemplates.cpp 	//定义WGui和WGuiInfoAdder类的模板
    │   ├── frameDisplayer.cpp 		//将Gui以某种模式显示出来
    │   ├── gui.cpp            		//根据用户输入，显示不同的Gui界面
    │   └── guiInfoAdder.cpp  		//将帧率，颜色等附加信息显示到GUI上
    ├── hand //检测手部关键点并绘制出来
    │   ├── defineTemplates.cpp  	 //定义WHandDetector,WHandDetectorFromTxt,WHandDetectorTracking,WHandDetectorUpdate,WHandExtractor,WHandRenderer模板类
    │   ├── handDetector.cpp   		 //获取所有人左右手的检测区域
    │   ├── handDetectorFromTxt.cpp 	 //从txt文件里加载手部矩阵
    │   ├── handExtractor.cpp		 //获取手部关键点
    │   ├── handRenderer.cpp  		// 对手部关键点渲染
    │   ├── renderHand.cpp   		//对手部关键点渲染，为handRenderer调用的功能型函数(renderhandKeypointsCpu)
    │   └── renderHand.cu          	//对手部关键点渲染，为faceRenderer调用的功能型函数(renderhandKeypointsGpu)
    ├── pose //获取SKe和各个关节点连接的坐标，绘制出来
    │   ├── bodyPartConnectorBase.cpp  //获取到poseKeypoints的值
    │   ├── bodyPartConnectorBase.cu   //该类功能未实现
    │   ├── bodyPartConnectorCaffe.cpp //该类调用bodyPartConnectorBase的函数，获取到poseKeypoints的值
    │   ├── defineTemplates.cpp        //定义WPoseExtractor和WPoseRenderer的模板类
    │   ├── poseExtractorCaffe.cpp     // 继承于类poseExtractor,调用bodyPArtConnectorCaffe获取获取到poseKeypoints的值
    │   ├── poseExtractor.cpp          //获取网络的基本参数的值
    │   ├── poseParameters.cpp         //获取ske字符串和index对应关系
    │   ├── poseRenderer.cpp           //对keypoints渲染
    │   ├── renderPose.cpp             //调用keypoints的renderKeypointsCpu对点和limb用CPU渲染
    │   └── renderPose.cu              //调用GPU对keypoints渲染
    ├── producer //获取视频源或图像源的信息
    │   ├── defineTemplates.cpp        //定义DatumProducer和WDatumProducer两个模板类
    │   ├── imageDirectoryReader.cpp   //加载图片作为帧输出，对图片的属性进行设置
    │   ├── producer.cpp               //对每帧图像进行处理(设置帧模式，对帧图像先转，播放停止)
    │   ├── videoCaptureReader.cpp     //处理视频中的帧的捕获
    │   ├── videoReader.cpp            //继承于videoCaptureReader类,获取视频留中的帧以及对帧属性设置
    │   └── webcamReader.cpp           //继承于videoReader类，实现对网络摄像头帧图像图区以及对帧属性设置
    ├── thread //定义多线程的模板
    │   └── defineTemplates.cpp       //定义线程的各个模板类
    ├── utilities //工具类，供别的模块调用的类
    │   ├── cuda.cpp                   //获取GPU和CudaBlocks的数目
    │   ├── errorAndLog.cpp            //将warnning和err信息写到日志里
    │   ├── fileSystem.cpp             //定义文件的输入输出的格式
    │   ├── flagsToOpenPose.cpp        //对openpose不同的参数，返回对应的flag(ex:返回渲染模式：CPU,GPU,NONE;对不同的模型返回模型标志)
    │   ├── keypoint.cpp               //对keypoint的数据进行缩放、修正以及渲染，为基础类，为其他类调用
    │   ├── openCv.cpp                 //处理和opencv参数的转换
    │   ├── profiler.cpp               //该类处理记录文件的函数某一行执行时间和CPU使用情况
    │   └── string.cpp                 //对字符串进行运算
    └── wrapper  //定义其他类需要使用的变量，统一赋值
        ├── defineTemplates.cpp 	//定义Wrapper类的模板
        ├── wrapperStructFace.cpp 	//定义检测渲染face所需要的变量，并统一赋值
        ├── wrapperStructHand.cpp 	//定义检测渲染手部所需要的变量，并统一赋值
        ├── wrapperStructInput.cpp 	//定义输入(images, video, webcam, etc)所需变量，并统一赋值
        ├── wrapperStructOutput.cpp 	//定义输出(small GUI, writing rendered results and/or pose data, etc.)所需变量，并统一赋值
        └── wrapperStructPose.cpp 	//定义姿态估计和渲染所需变量，并统一赋值
```