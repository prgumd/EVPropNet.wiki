# Running Testing Code On Your Own Event Data

- Collect data using either a DSLR or a [high speed camera](https://www.krontech.ca/store/Cameras-c21981408/?gclid=Cj0KCQjwiqWHBhD2ARIsAPCDzamhdACEIoPf6ab8MLIH2Er8hgJw-ro6ldrFZP2FJScPMd4Ux9Y88bkaAgshEALw_wcB) or a [raspberrypi camera](https://www.youtube.com/watch?v=m7gUZpjF-1s). Note that you'll need a lot of bright artificial light or super high ISO for fast shutter speeds. 

- Now you can convert them to events using a fancy video to event convertor like [v2e](https://github.com/SensorsINI/v2e) or use our simple matlab script for a naive method.

 - First convert the video file to frames using any tool of your choice with the naming convention `frame%06d.png`. A matlab script to do the same is given in `Script/Vid2Frames.m`. Be sure to change the values of `ImgFormat`, `ReadPath` and `WritePath` to the correct paths.
 - Now, run the `Script/EventGenFromFrames.m` script and be sure to set the correct value for `ReadPath` and `WritePath`.   
 - You can download a video of the propeller shot with a Nikon D850 camera at 1/4000 shutter speed, ISO 25600, F8 from [here](https://drive.google.com/file/d/13Qh28A4aRDiGssFcQ_4Y6vHVj5xGgUAj/view?usp=sharing), the image sequence for the same resized to 128x128 can be found [here](https://drive.google.com/file/d/16kigELyxNkGUYxuZfvlWU-CnlrGleI12/view?usp=sharing), the event sequence generated using the naive method can be found [here](https://drive.google.com/file/d/16kigELyxNkGUYxuZfvlWU-CnlrGleI12/view?usp=sharing) and finally, the outputs of our network can be found [here](https://drive.google.com/file/d/14wT-j_GYUb3sefairUi_Iemd58yE1iWT/view?usp=sharing).

Here's an example of non event data with EVPropNet output for the above sequence:


![D850 Sequence](https://github.com/prgumd/EVPropNet/blob/main/assests/D850Sequence.gif)
![D850 Output](https://github.com/prgumd/EVPropNet/blob/main/assests/D850Outputs.gif)


Now follow the instructions of [Running Test Code On Sample data](Test-Code-On-Sample-Data) to run the test code on your own data. Note that this approach will not work as well as data collected from a real event camera. 




