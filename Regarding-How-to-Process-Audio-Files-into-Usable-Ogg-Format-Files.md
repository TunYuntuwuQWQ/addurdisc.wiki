**Introduction: This tutorial uses [FFmpeg](https://ffmpeg.org/). You can also use your preferred audio editor, but that is beyond the scope of this tutorial.**

***

**P1: Download and Configure FFmpeg**

You can find tutorials on how to install FFmpeg on websites like YouTube,TikTok,Bilibili, which might be more helpful. Here, we'll use Windows as an example. If you only need to check the audio processing part of the tutorial, scroll down to P2.

**1.** Open FFmpeg's [official download page](https://ffmpeg.org/download.html), and find the download link for your operating system in "More downloading options" - "Get packages & executable files".
You should click in the order shown below. The first link downloads slower, and the second link may not be accessible in some regions.

![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/6609c8f8-ea8a-4f7e-a681-8d279a3fcd5b)

  If you choose the first link, you should find "release builds" on the redirected page and choose one of "ffmpeg-release-full.7z" or "ffmpeg-release-full-shared.7z" to download.

![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/a71dbfd8-16b6-4114-88d3-ff238ce07776)

  If you choose the second link, you can directly see "ffmpeg-master-latest-win64-gpl.zip" and "ffmpeg-master-latest-win64-gpl-shared.zip" on the redirected page. Choose one to download.

![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/070aa3e2-751f-4ded-a668-70cf6ae40f5e)

**2.** Then, choose a location to extract and open the downloaded compressed file, and add the bin directory to the environment variable Path.
   For example, if this is its directory:
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/72abe7f1-0e93-4e0a-bca0-6a48db806af8)
   You should right-click on "This PC", select "Properties", find "Advanced system settings" on the pop-up page, select "Environment Variables..." in the bottom right corner of the window, then find "Path" in the system variables, click and select Edit - New, enter the field "D:\ffmpeg\ffmpeg-master-latest-win64-gpl\bin", press Enter, and select "OK" twice and "Apply" once.
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/08fa192f-7f5c-43b4-8abd-ec7a32707b5e)

**3.** Now you have completed the installation of FFmpeg. Next, check P2 to edit your audio files.
***

**P2: Processing Audio Files**

**1.** First, find the directory where you store your audio files, click the address bar, type "cmd" and press Enter.
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/a60d23c4-a3d1-46c8-9f88-66ddea87da8b)
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/82fe02f9-5fe2-4a06-860a-d26ac5b9b64f)
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/af177e55-eeec-4ff8-8430-64a2700e5af5)

**2.** In the black window that pops up, enter the following code and press Enter to convert the file to ogg format.
**`ffmpeg -i your_filename output_filename.ogg`**
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/42b3838e-cdfd-4dbd-a57d-a36f98dcf99c)

**3.** After the program finishes processing, check the cmd window to see if the ogg file contains a cover video stream.
Example:
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/c2573248-e01c-48e8-95e3-fed3b65b2000)

Looking at the red line part, it is easy to find that Stream #0:0 is a video stream containing information about the song cover, which will prevent the game from correctly reading and playing the audio, while Stream #0:1 is the audio stream we need. Let's continue to extract the audio stream.

Enter the following code and press Enter to extract the audio stream Stream #0:1 into another file.
**`ffmpeg -i output_filename.ogg -map 0:1 -c copy output_audio_filename.ogg`**

In the previous example, we should do this:
****
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/0d336ea7-60df-48a2-8a3f-9476405730f4)

After the program finishes processing, we have an audio file with only the audio stream.
![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/bc9581f6-c133-4d7f-9fce-4b5964f30373)

**4.** Finally, you have a usable ogg format audio file that you can add to the game! (Remember that the file name should not contain characters other than lowercase letters, numbers, "-._")

**5.** Note: If you need stereo, distance attenuation, and other playback effects, you need to convert the audio file to mono. The operation is as follows:
**`ffmpeg -i input_filename.ogg -ac 1 output_filename.ogg`**

![image](https://github.com/TunYuntuwuQWQ/addurdisc/assets/131483483/2f32f34b-c6ac-4b0a-9232-2a585ee499ed)