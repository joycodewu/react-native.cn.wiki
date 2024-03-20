1.rn共计有三层:c,java(native),js
2.js的调试使用hermes自带的profile工具即可,生成火焰图,图片如下
3.c及java层可用simpleperf来记录
3.1目前按比较疑惑的是火焰图中没有出现调用关系,如com.demo0312这个应用下,就是最直接的系统函数调用了,没有中间调用关系,如下图所示
![image](https://github.com/joycodewu/react-native.cn/assets/99854523/5e861dbd-5c9f-4c41-9d5d-f9655a836214)
3.2目前看上去火焰图如下
![image](https://github.com/joycodewu/react-native.cn/assets/99854523/eeae59ee-5721-4203-84d2-bee6a706762b)
中间的函数调用栈无打点信息,不知道是否是因为采样率不足导致的
这里java和c都是有的,其中com.demo0312_2里包含了一些系统调用,同时也包括ui线程的系统调用,如下图
![image](https://github.com/joycodewu/react-native.cn/assets/99854523/a37f8566-485e-4531-af6d-6b2f2fa82bfc)


目前最大的问题就是粒度太细了,无法将这些和类似于invokeCallback这种粒度的函数对应起来
![image](https://github.com/joycodewu/react-native.cn/assets/99854523/301c362c-a786-4ddb-9e82-aa6c4bfad5c2)


### 记录waterfall的一次调用栈

1.UIMananger
1.1处理事件分发,第一颗树中全部是事件分发相关的函数
![image](https://github.com/joycodewu/react-native.cn/assets/99854523/99b28e90-0cbb-4160-973e-66d96fdf04d8)
![image](https://github.com/joycodewu/react-native.cn/assets/99854523/92ba5e30-0bef-4a06-ae87-96610ae7ae81)
1.2开始doframe
![image](https://github.com/joycodewu/react-native.cn/assets/99854523/979615dc-88bf-478e-852c-0bcea0f65d6c)

2.RenderThread
如图所示,在doframe中,会调用一个android.view.ViewRootImpl.draw函数,HardwareRender.syncAndDrawFrame是和render线程中渲染任务同步发起的
![image](https://github.com/joycodewu/react-native.cn/assets/99854523/f381e4fa-4e2c-4f85-b965-885b2659f094)
![image](https://github.com/joycodewu/react-native.cn/assets/99854523/30a4aeeb-0144-4234-8e73-7317cda6b2aa)

dispatchMessage会向render线程发起一次任务,android.os.MessageQueue.next会进行一次任务同步,这里每次都会向render发起一次任务
![image](https://github.com/joycodewu/react-native.cn/assets/99854523/5c9fe4f2-a309-4b79-aa08-a3841c47bfe8)
render线程的具体任务就是在调用gpu和loop中循环往复
![image](https://github.com/joycodewu/react-native.cn/assets/99854523/b50450d9-6e7b-4bef-88cc-709e605abc51)

3.mqt_js
![image](https://github.com/joycodewu/react-native.cn/assets/99854523/e4772805-f954-484b-9f29-178565a302d3)
其实和render线程也类似,通过bridge(libjni)调用libhermes这样的形式


写一个定时器自动加载页面的app,然后抓取其中的函数
在结果中屏蔽掉不想看的内容,把图片穿起来
完成上述任务之后,再用debugso版本的再profile一遍

以下是hermes引擎执行的trace图,应该就是从这里开始的
![image](https://github.com/joycodewu/react-native.cn/assets/99854523/f9ae54a7-d8fc-46ae-be15-94f7ffb6a188)





