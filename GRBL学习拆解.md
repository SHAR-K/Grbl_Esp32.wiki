Welcome to the Grbl_Esp32 wiki!

该wiki用来记录一下学习grbl的过程，提高作为嵌入式工程师的能力。初步判断包含一下几点：
* RTOS实时操作系统
* c++语法，指针等
* 运动控制算法

祝自己不断更。

# 开发环境
开发环境：vscode  
需要安装插件platformIO。安装后可编译，烧录  
# 启动顺序
## [platformio.ini](https://github.com/SHAR-K/Grbl_Esp32/blob/main/platformio.ini)
该文件配置板子主要信息，芯片，波特率等，按需配置  
## [Grbl_Esp32.ino](https://github.com/SHAR-K/Grbl_Esp32/blob/main/Grbl_Esp32/Grbl_Esp32.ino)  
arduino标准循环，从此处开始`ctrl+左键`开始深入学习grbl
```
void setup() {  //初始化grbl
    grbl_init();
}
void loop() {   //grbl主循环开始
    run_once();
}
```
### grbl_init()  
该文件进行了grbl一些功能的初始化，包含了最主要的库文件  //需要链接到后面的库解析  
[`#include "grbl.h"`](https://github.com/SHAR-K/Grbl_Esp32/blob/main/Grbl_Esp32/Grbl_Esp32.ino)  