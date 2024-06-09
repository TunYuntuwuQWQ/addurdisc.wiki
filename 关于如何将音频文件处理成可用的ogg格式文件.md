**前情提要,此教程所用工具为[FFmpeg](https://ffmpeg.org/),你也可以选用你熟悉的音频编辑器,但那并不在此教程讨论的范畴内.**

***

**P1:下载并配置FFmpeg**

你可以在bilibili等视频网站搜到关于如何安装FFmpeg的教程,那可能对你更有帮助,这里只以Windows举例叙述,如果你只需要查看音频处理部分教程,直接下滑查看P2即可.

**1.**打开FFmpeg的[官方下载页面](https://ffmpeg.org/download.html),在"More downloading options"-"Get packages & executable files"中找到对应你操作系统的下载链接.
你应该按下图顺序点击,第一个链接下载较慢,第二个链接部分地区可能不能直接访问,

<img width="485" alt="PixPin_2024-06-09_11-19-05" src="https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/6609c8f8-ea8a-4f7e-a681-8d279a3fcd5b">

  如果你选择第一个链接,你应该在跳转后的网页找到"release builds",并在"ffmpeg-release-full.7z","ffmpeg-release-full-shared.7z"中选择一个下载.

<img width="606" alt="PixPin_2024-06-09_11-21-10" src="https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/a71dbfd8-16b6-4114-88d3-ff238ce07776">

  如果你选择第二个链接,你可以直接在跳转后的网页看到"ffmpeg-master-latest-win64-gpl.zip","ffmpeg-master-latest-win64-gpl-shared.zip",在其中选择一个下载.

<img width="671" alt="PixPin_2024-06-09_11-25-31" src="https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/070aa3e2-751f-4ded-a668-70cf6ae40f5e">

**2.**之后,选择一个位置解压并打开你下载到的压缩包,将其中的bin目录添加到环境变量Path中.
   举例:如果这是他所在的目录,
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/72abe7f1-0e93-4e0a-bca0-6a48db806af8)
   那你应该右键此电脑,选择属性,在弹出的页面中找到"高级系统设置",选择弹出的窗口右下角的"环境变量...",然后在系统变量中找到"Path",点击并选择编辑-新建,输入字段"D:\ffmpeg\ffmpeg-master-latest-win64-gpl\bin",按下回车(Enter),选两次"确定"一次"应用".
<img width="1259" alt="PixPin_2024-06-09_11-29-14" src="https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/08fa192f-7f5c-43b4-8abd-ec7a32707b5e">

3.这样,你就完成了FFmpeg的安装,接下来查看P2,编辑你的音频文件吧.
***

**P2:处理音频文件. **

**1.**首先找到你存放音频文件的目录,单击地址栏输入"cmd"并回车.
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/a60d23c4-a3d1-46c8-9f88-66ddea87da8b)
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/82fe02f9-5fe2-4a06-860a-d26ac5b9b64f)
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/af177e55-eeec-4ff8-8430-64a2700e5af5)

**2.**在弹出来的黑色窗口中输入以下代码并按下回车,将文件转换为ogg格式.
**`ffmpeg -i 你要处理的文件名 输出的文件.ogg`**
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/42b3838e-cdfd-4dbd-a57d-a36f98dcf99c)

**3.**等待程序处理完成后,查看cmd窗口,检查ogg文件是否包含一个封面的视频流.
示例:
<img width="972" alt="PixPin_2024-06-09_11-37-21" src="https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/c2573248-e01c-48e8-95e3-fed3b65b2000">

查看红线部分不难发现,Stream #0:0 是一个视频流(Video),包含歌曲封面相关的信息,而它会使游戏无法正确读取音频并播放,而Stream #0:1是我们需要的音频流(Audio),让我们继续操作以提取出音频流.

输入以下代码并回车,将音频流Stream #0:1提取到另一个文件中.
**`ffmpeg -i 刚刚输出的文件.ogg -map 0:1 -c copy 输出的音频文件.ogg`**

在刚刚的例子中,我们应该这样做:
****
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/0d336ea7-60df-48a2-8a3f-9476405730f4)

等待程序处理完成后,我们便拥有了一个只有音频流的音频文件.
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/bc9581f6-c133-4d7f-9fce-4b5964f30373)

**4.**最后,你得到了一个可用的ogg格式音频文件,你可以把它添加进入游戏了!(记得文件名不要有小写字母,数字,"-._"以外的字符)

**5.**另:如果你需要立体声,距离衰减等播放效果,你需要再把音频文件转换为单声道,操作方式如下
**`ffmpeg -i 输入的文件.ogg -ac 1 输出的文件.ogg`**

![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/2f32f34b-c6ac-4b0a-9232-2a585ee499ed)
