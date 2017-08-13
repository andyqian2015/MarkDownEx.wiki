#***Core文件夹里类的函数功能释意***
***
## Array
```
1:explicit Array(const int size)     						//构建一个size大小的Array

2:explicit Array(const std::vector<int>& sizes = {}) 				//用vector容器构建一个Array,比如sizes = {3,5,2}等价于 new T[3*5*2]

3:Array(const int size, const T value) 						//构建一个size尺寸的数组，数组每个值默认为value

4:Array(const std::vector<int>& sizes, const T value) 				//利用类似2构建数组，只是每个值默认为value

5:Array<T>(const Array<T>& array) 						//利用array构建数组

6：Array<T>& operator=(const Array<T>& array) 					//复制数组

7：Array<T>(Array<T>&& array) 							//复制array数组内容，将array数组内存释放掉

8：Array<T>& operator=(Array<T>&& array) 					//类似于5，复制array数组中的内容

9：Array<T> clone() const 							//复制数组数据，即使复制的数据更改了，原始数据内容不会更改

10：void reset(const int size) 							//为数组分配制定大小的空间，类似于1

11：void reset(const std::vector<int>& sizes = {}) 				//功能类似于2

12：void reset(const int size, const T value) 					//功能类似于3

13：void reset(const std::vector<int>& sizes, const T value) 			//功能类似于4

14：void setFrom(const cv::Mat& cvMat) 						//将矩阵的值赋给Array

15:void setTo(const T value)   							//将制定寄存器分配值value

16:int Array<T>::getSize(const int index) const 				//获取一个msize[index]大小的vector  //msize是什么 ？

17:inline size_t getVolume() const 						//获取分配元素的总数

18：size_t Array<T>::getVolume(const int indexA, const int indexB) const 	//返回在indexA和indexB之间的元素总数

19：const cv::Mat& getConstCvMat() const 					//返回一个cv::Mat，该矩阵值不可更改

20：cv::Mat& Array<T>::getCvMat() 						// 类似于19，但返回的矩阵可更改

21：const std::string Array<T>::toString() const 				//用字符串形式返回整个数组数据

22：int getIndex(const std::vector<int>& indexes) const				 //将多维指数转化成等价的一维指数 ？

23：int Array<T>::getIndexAndCheck(const std::vector<int>& indexes) const	 //类似于函数22，但是indexes的size必须和mSize大小一致

24：void Array<T>::setCvMatFromSharedPtr() 					//设置一个矩阵，使得他指向boost::shared_ptr指针指向的数据

25： T& commonAt(const int index) const 					//返回一个数据在index位置的不可修改的指针
```



