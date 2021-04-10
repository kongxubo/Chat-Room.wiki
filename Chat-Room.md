### case2：聊天室

##### 第一步：完成界面搭建。
![](https://github.com/kongxubo/Chat-Room/blob/main/%E8%81%8A%E5%A4%A9%E5%AE%A4.png)

->  窗体：JFrame           ->  窗体标题：title           ->文本域：JPanel        

->  面板：JPanel            ->  文本框：JTextArea      ->按钮：JButton

##### 第二步：通信。

使用网络编程完成数据的传输（TCP协议）


（A端）

1.  创建一个套接字

2.  等待B端的连接
3.  获取socket通道的输入法（输入流实现读取数据，一行一行读取）
4.  获取socket通道的输出流（输出流实现写出数据，写一行换一行，刷新）
5.  关闭socke通道

（B端） 

1.  创建一个套接字（尝试连接）

2.  获取socket通道的输入法
3.  获取socket通道的输出流
4.  关闭socke通道

##### 第三步：实现发送按钮的功能

1. 创建JButton监听事件ActionListener
2. 获取文本框中发送的内容和时间
3. 拼接需要发送的数据内容
4. 自己文本框内也需要显示
5. 发送
6. 清空文本框内容
7. 把聊天记录写入文档

##### 第四步：保存聊天记录

