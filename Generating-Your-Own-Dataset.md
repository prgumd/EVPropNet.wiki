# Generating Your Own Data for Training

To generate your own dataset run the `Code/GenData.py` script. 

The following command-line arguments are provided and need to be adapted as required.
- `--BgImgPath`: Path from where the background images are read. We used `MSCOCO-train2014` dataset as the background images to generate data. You can download it from [here](http://images.cocodataset.org/zips/train2014.zip). Although, you can use any dataset which has images of higher resolution than the images you are generating (Default Image Size: 480x480).
- `--ImgFormat`: Image format, Default: `jpg`
- `--NumImages`: Number of images to generate, Default:10
- `--WritePath`: Path to save dataset/images