# Running Testing Code On Your Own Event Data

- Collect data using either a DSLR or a [high speed camera](https://www.krontech.ca/store/Cameras-c21981408/?gclid=Cj0KCQjwiqWHBhD2ARIsAPCDzamhdACEIoPf6ab8MLIH2Er8hgJw-ro6ldrFZP2FJScPMd4Ux9Y88bkaAgshEALw_wcB) or a [raspberrypi camera](https://www.youtube.com/watch?v=m7gUZpjF-1s). Note that you'll need a lot of bright artificial light or super high ISO for fast shutter speeds. 

- Now you can convert them to events using a fancy video to event convertor like [v2e](https://github.com/SensorsINI/v2e) or use our simple matlab script for a naiive method.

	- First convert the video file to frames using any tool of your choice with the naming convention `frame%06d.png`. A matlab script to do the same is given in `Matlab/Vid2Frames.m`. Be sure to change the values of `ImgFormat`, `ReadPath` and `WritePath` to the correct paths.
	- Now, run the `Matlab/EventGenFromFrames.m` script and be sure to set the correct value for `ReadPath` and `WritePath`. 

Now follow the instructions of [Running Test Code On Sample data](Test-Code-On-Sample-Data) to run the test code on your own data. Note that this approach will not work as well as data collected from a real event camera. 




