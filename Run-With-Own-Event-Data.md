# Running Testing Code On Your Own Event Data

## Collect Your Own Data
Collect the event data as a ROSBag using the provided event camera driver. We recommend using a newer generation event camera because of better noise performance. We used the [Samsung Gen3 DVS](http://rpg.ifi.uzh.ch/docs/CVPR19workshop/CVPRW19_Eric_Ryu_Samsung.pdf) but either the [CelePixel](https://www.celepixel.com/) or the [Davis346](https://inivation.com/wp-content/uploads/2019/08/DAVIS346.pdf) or the  [Prophesee](https://www.prophesee.ai/event-based-sensor-packaged/) camera.


- Once the ROSBag is obtained, we need to save these events into a CSV file which can be read by our Matlab script to generate event frames. The ROSBag to CSV conversion script assumes that the events are in [this format](https://github.com/uzh-rpg/rpg_dvs_ros/tree/master/dvs_msgs/msg). Run the [`Scripts/BagToEvents.py`](https://github.com/prgumd/EVPropNet/blob/main/Code/Scripts/BagToEvents.py) script as follows:

```python 
python BagToEvents.py --BagFileName='<Path_to_ROSBag_File>.bag' --TopicName='<ROSTopic_Name>' --WriteFileName='<Path_where_to_SAVE>.csv'
```

An example is given below:
```python
python BagToEvents.py --BagFileName='Propellers.bag' --TopicName='/samsung/left/camera/events' --WriteFileName='./EVPropNet.csv'
```

- Finally, run the `Scripts/CSVToEventFrames.m` MATLAB script by changing the `FileName` variable to the CSV file and `BasePath` to the folder in which CSV is present in order to obtain the event frames in `WriteBasePath`.


Now follow the instructions of [Running Test Code On Sample data](Test-Code-On-Sample-Data) to run the test code on your own data.

