# **gui模块函数释义**
***
## 1:defineTemplates
```
//定义WGui和WGuiInfoAdder的模板类
DEFINE_TEMPLATE_DATUM(WGui);
DEFINE_TEMPLATE_DATUM(WGuiInfoAdder);
```
## 2:frameDisplayer
```
1:void FrameDisplayer::initializationOnThread() 					//创建一个窗体，进行显示

2：void FrameDisplayer::displayFrame(const cv::Mat& frame, const int waitKeyValue) 	//将frame显示出来

3：void FrameDisplayer::setGuiDisplayMode(const GuiDisplayMode displayMode) 		//设置Gui显示模式

4：void FrameDisplayer::switchGuiDisplayMode() 						//FullScreen模式和Windowed模式切换
```
# 3:gui
```
1:inline void showGuiHelp() 										//显示help页面

2：void handleWaitKey(bool& guiPaused, FrameDisplayer& mFrameDisplayer, std::vector<std::shared_ptr<PoseExtractor>>& mPoseExtractors,
                       std::vector<std::shared_ptr<PoseRenderer>>& mPoseRenderers, std::shared_ptr<std::atomic<bool>>& isRunningSharedPtr,
                       std::shared_ptr<std::pair<std::atomic<bool>, std::atomic<int>>>& spVideoSeek) 	//键盘输入不同按键，对Gui显示设置

3: void handleUserInput(FrameDisplayer& mFrameDisplayer, std::vector<std::shared_ptr<PoseExtractor>>& mPoseExtractors,
                 std::vector<std::shared_ptr<PoseRenderer>>& mPoseRenderers, std::shared_ptr<std::atomic<bool>>& isRunningSharedPtr,
                 std::shared_ptr<std::pair<std::atomic<bool>, std::atomic<int>>>& spVideoSeek) 		//等待键盘输入，根据键盘输指定在Gui将相应内容显示出来

4：void Gui::initializationOnThread() 									//创建一个窗体进行显示

5：void Gui::update(const cv::Mat& cvOutputData) 							//如果返回的帧图像有效，将其显示出来，并处理用户键盘输入
```
# 4：guiInfoAdder
```
1: void updateFps(unsigned long long& lastId, double& fps, unsigned int& fpsCounter, std::queue<std::chrono::high_resolution_clock::time_point>& fpsQueue,
                   const unsigned long long id, const int numberGpus)											    //对帧率更新

2:void GuiInfoAdder::addInfo(cv::Mat& cvOutputData, const Array<float>& poseKeypoints, const unsigned long long id, const std::string& elementRenderedName) //将一些附加的信息显示到Gui上
```
