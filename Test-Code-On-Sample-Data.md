# Running Testing Code On Sample Data

## Download Code
- Download the code by running cloning this repository
```
git clone https://github.com/prgumd/EVPropNet
```

## Dependencies
You'll need the following dependencies to run our code.
- OpenCV 3.3
- TensorFlow 1.14 (GPU or CPU version)
- Appropriate Cuda and Cudnn version for your Tensorflow and Ubuntu
- Matplotlib
- tqdm
- Numpy
- Termcolor

We've tested the code on both Ubuntu 16.04 and 18.04 using Tensorflow 1.14 on GPU using Python 3.6.

## Download Sample Data
- Simulated data can be downloaded from [here](https://drive.google.com/file/d/1-OqB6hU4nsh0RFcRix9sT5Nx78rXph1V/view?usp=sharing).
- Real data can be downloaded from [here](https://drive.google.com/file/d/1K077HEDimjG7k5a--9A2YfxXA-9MJRBk/view?usp=sharing).

## Download the model
- The model for Float inputs from [here](https://drive.google.com/file/d/1o7SZeZ5gyt5m-fUEl8vFDg4gpftZVArq/view?usp=sharing).

## Running the code
Run the Test code by using the following command from the `Code` folder
```
python3 Test.py --CheckPointPath=<Path_to_model_folder>/49model.ckpt --WritePath=<Path_to_output_folder>/ --TestMode=S  --Input=<Path_to_Image_folder>/1.png
```

Sample example to run for a single image:
```
python3 Test.py --CheckPointPath=/media/nitin/Education/DVSProp/CheckPoints/SingleStyleProp/49model.ckpt --WritePath=/media/nitin/Education/DVSProp/Outputs/ --TestMode=S  --Input=/media/nitin/Education/DVSProp/1.png
```

Sample example to run for multiple images:
```
python3 Test.py --CheckPointPath=/media/nitin/Education/DVSProp/CheckPoints/SingleStyleProp/49model.ckpt --WritePath=/media/nitin/Education/DVSProp/Outputs/ --TestMode=M --Input=/media/nitin/Education/DVSProp/ --ImgFormat=png
```

One can use the following command-line arguments:

Commonly used:

- `--CheckPointPath`: Path to the saved model.
- `--GPUDevice`: What GPU do you want to use? -1 for CPU.
- `--Input`: Image Path should include extension if using single-mode else doesnt
- `--TestMode`: S: Single, M: Multiple, if using S, `--Input` should include the image format extension, if using M, `--Input` should **not** include the image format extension
- `--ImgFormat`: Image extension only used for M mode
- `--WritePath`: Path to save results
- `--Vis`: 0 for disabling and 1 for enabling visualization of outputs
- `--ImgSize`: Image Size as a list, Default: [480,480,1] **Do not use spaces.**
 
Deprecated:
- `--NetworkType`
- `--UncType`

Rarely Used:
- `--NetworkName`: Name of network file.
- `--InitNeurons`: Number of starting neurons. Use the same value that the network was trained on.
- `--Suffix`: Suffix for Naming Network, only used if you want to use multiple networks
- `--GT`: Ground Truth Path

