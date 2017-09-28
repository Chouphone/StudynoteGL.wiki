### openGl study note
GL程序的基本组成与运行思路

- GL全局变量的声明。
- init():建立即将交给渲染器的目标（你要画什么，顶点等信息）
- display():启动渲染，分为3步进行。
  - 1.清除设置，glClear()。
  - 2.告诉设备准备开始渲染。
  - 3.你要的东西就画到显示器上了。
- main();总控，事件控制等。

GL的语法

- 库里的东西都是gl开头的。
- 数据结构别称GL版：
  ![](http://imglf3.nosdn.127.net/img/UkxTYXJZYnFTSndtVTJmazhYSzdSdnNOdVRpdjdqN3kwWVMyRkRUWEwzY2dRRWpIR0dmOXdRPT0.png?imageView&thumbnail=500x0&quality=96&stripmeta=0&type=jpg)
- 绘图管线，绘图过程(rendering pipeline)：
  - 由一系列着色器(shader)处理基本几何信息，然后光栅器会把原始数据分为很多个片段，为每个片段启动一个fragment shader去实现图像。
  ![](http://imglf6.nosdn.127.net/img/UkxTYXJZYnFTSndtVTJmazhYSzdSZ1pDQnJ2N1FhaGVjMzJjMnpBcUJ3czgzT2VRRk1HVmZnPT0.png?imageView&thumbnail=500x0&quality=96&stripmeta=0&type=jpg)
  - 准备数据：openGL需要所有数据都存放在buffer 对象里。一般是用glBufferData()函数来处理的。
  - 传输数据给openGL：当buff初始化过后，调用开始渲染的指令glDrawArrays()。渲染的过程实际上是在把一系列的顶点数据（vertex）传输给OPenGL的绘图服务。
  - Vertex Shading：当有顶点数据传输并要求进行渲染的时候，这个着色器将会处理数据流中关于顶点的数据（当数据没有被提前光栅化时），这个程序可能非常简单，比如直接把数据传给更加复杂的着色器，让它去计算这些顶点在屏幕该被画在什么位置。
