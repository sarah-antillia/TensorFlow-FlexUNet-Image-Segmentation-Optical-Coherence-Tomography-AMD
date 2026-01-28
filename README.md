<h2>TensorFlow-FlexUNet-Image-Segmentation-Optical-Coherence-Tomography-AMD (2026/01/29)</h2>
Sarah T.  Arai<br>
Software Laboratory antillia.com<br><br>
This is the first experiment of Image Segmentation for <b>Optical Coherence Tomography of Wet Age-related Macular Degeneration (AMD) Lesions</b> based on our <a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet</a> 
(TensorFlow Flexible UNet Image Segmentation Model for Multiclass) , 
and 
<a href="https://drive.google.com/file/d/1fPpUsSP6WFUc8d2HRqClnXSopvDvSRFs/view?usp=sharing">
<b>AMD-SD-ImageMask-Dataset.zip</b></a> with colorized masks, which was derived by us from <br><br>
<a href="https://www.kaggle.com/datasets/gaoweihao/amd-sd/data">
<b>AMD-SD</b> </a> on the kaggle.com.
<br><br>

<hr>
<b>Actual Image Segmentation for AMD-SD Images of 570x380 pixels </b><br>
As shown below, the inferred masks predicted by our segmentation model trained by the dataset appear similar to the ground truth masks.
<br>
<b>rgb_map = {SRF:red, PED:blue, IRF:green, yellow, IS/OS:mazenda} </b>
<br><br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/images/10009.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/masks/10009.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test_output/10009.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/images/10138.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/masks/10138.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test_output/10138.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/images/10297.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/masks/10297.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test_output/10297.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>1  Dataset Citation</h3>
The dataset used here was derived from <br><br>
<a href="https://www.kaggle.com/datasets/gaoweihao/amd-sd/data">
<b>AMD-SD</b> </a> <br>
An Optical Coherence Tomography Image Dataset for wet AMD Lesions Segmentation
<br><br>
<b>About Dataset</b><br>
This is a processed dataset used for medical image segmentation.<br>
[0]---background<br>
[1]---SRF<br>
[2]---PED<br>
[3]---IRF<br>
[4]---SHRM<br>
[5]---IS/OS<br>
<br>
FOR MORE DETAILS PLEASE REFER TO THE related article: <a href="https://www.nature.com/articles/s41597-024-03844-6">
https://www.nature.com/articles/s41597-024-03844-6</a>
<br><br>
Wet Age-related Macular Degeneration (wet AMD) significantly affects vision and is commonly diagnosed with Optical Coherence Tomography (OCT), 
a valuable tool for its cost-effective, non-invasive, and repeatable imaging capabilities. <br>
Despite OCT's advantages, the development of algorithms for wet AMD has been hindered by a lack of high-quality datasets. <br>
To bridge this gap, we present the comprehensive AMD-SD OCT Segmentation Dataset, featuring 3049 B-scan images from 138 patients 
with detailed annotations for key wet AMD features. <br>
This dataset is crucial for advancing the accuracy and reliability of segmentation algorithms and supports the development of AI-assisted clinical applications for wet AMD.
<br><br>
<b>License</b><br>
<a href="https://creativecommons.org/publicdomain/zero/1.0/">CC0: Public Domain</a>
<br>
<br>
Please see also: <a href="https://github.com/openmedlab/Awesome-Medical-Dataset/blob/main/resources/AMD-SD.md">AMD-SD</a>
<br><br>
<h3>
2 AMD-SD ImageMask Dataset
</h3>
 If you would like to train this AMD-SD Segmentation model by yourself,
please down load our dataset <a href="https://drive.google.com/file/d/1fPpUsSP6WFUc8d2HRqClnXSopvDvSRFs/view?usp=sharing">
<b>AMD-SD-ImageMask-Dataset.zip</b>
</a> on the google drive,
expand the downloaded , and put it under <b>./dataset/</b> to be.
<pre>
./dataset
└─AMD-SD
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>
<br>
<b>AMD-SD Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/AMD-SD/AMD-SD_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images of train and valid datasets is large enough to use for a training set of our segmentation model.
<br><br>

<b>Train_images_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/AMD-SD/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_masks_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/AMD-SD/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3 Train TensorflowFlexUNet Model
</h3>
 We trained AMD-SD TensorflowFlexUNet Model by using the following
<a href="./projects/TensorFlowFlexUNet/AMD-SD/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/AMD-SD and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
, which simply runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>

<b>Model parameters</b><br>
Defined a small <b>base_filters=16</b> and a large <b>base_kernels=(11,11)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large num_layers (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
image_width    = 512
image_height   = 512
image_channels = 3
input_normalize = True
normalization  = False
num_classes    = 6
base_filters   = 16
base_kernels  = (11,11)
num_layers    = 8
dropout_rate   = 0.05
dilation       = (1,1)
</pre>

<b>Learning rate</b><br>
Defined a small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>

<b>Loss and metrics functions</b><br>
Specified "categorical_crossentropy" and "dice_coef_multiclass".<br>
<pre>
[model]
loss           = "categorical_crossentropy"
metrics        = ["dice_coef_multiclass"]
</pre>
<b >Learning rate reducer callback</b><br>
Enabled learing_rate_reducer callback, and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.5
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with patience parameter.
<pre>
[train]
patience      = 10
</pre>
<b></b><br>
<b>RGB color map</b><br>
rgb color map dict for AMD-SD 1+5 classes.<br>
<pre>
[mask]
mask_file_format = ".png"
;AMD-SD 1+5
;         Background,    SRF:blue,    PED:red,      IRF:green,    SHRM:yellow,     IS/OS:cyan     
rgb_map = {(0,0,0):0,  (0,0,255):1, (255,0,0):2, (0,255,0):3, (255,255,0):4, (0,255,255):5,} 
</pre>
<b>Epoch change inference callbacks</b><br>
Enabled epoch_change_infer callback.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
epoch_changeinfer        = False
epoch_changeinfer_dir    = "./epoch_changeinfer"
num_infer_images         = 6
</pre>
By using this epoch_change_infer callback, on every epoch_change, the inference procedure can be called
 for 6 images in <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> <br> 
<b>Epoch_change_inference output at starting (1,2,3,4)</b><br>
<img src="./projects/TensorFlowFlexUNet/AMD-SD/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middle-point (17,18,19,20)</b><br>
<img src="./projects/TensorFlowFlexUNet/AMD-SD/asset/epoch_change_infer_at_middlepoint.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (34,35,36,37)</b><br>
<img src="./projects/TensorFlowFlexUNet/AMD-SD/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>

<br>
In this experiment, the training process was stopped at epoch 37 by EarlyStoppingCallback.<br><br>
<img src="./projects/TensorFlowFlexUNet/AMD-SD/asset/train_console_output_at_epoch37.png" width="880" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/AMD-SD/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/AMD-SD/eval/train_metrics.png" width="520" height="auto"><br>

<br>
<a href="./projects/TensorFlowFlexUNet/AMD-SD/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/AMD-SD/eval/train_losses.png" width="520" height="auto"><br>
<br>
<h3>
4 Evaluation
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/AMD-SD</b> folder,<br>
and run the following bat file to evaluate TensorflowFlexUNet model for AMD-SD.<br>
<pre>
>./2.evaluate.bat
</pre>
This bat file simply runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetEvaluator.py  ./train_eval_infer.config
</pre>
Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/AMD-SD/asset/evaluate_console_output_at_epoch37.png" width="880" height="auto">
<br><br>Image-Segmentation-AMD-SD

<a href="./projects/TensorFlowFlexUNet/AMD-SD/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_crossentropy) to this AMD-SD/test was low, and dice_coef_multiclass  high as shown below.
<br>
<pre>
categorical_crossentropy,0.0227
dice_coef_multiclass,0.9885
</pre>
<br>
<h3>5 Inference</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/AMD-SD</b> folder<br>
,and run the following bat file to infer segmentation regions for images by the Trained-TensorflowFlexUNet model for AMD-SD.<br>
<pre>
>./3.infer.bat
</pre>
This simply runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/AMD-SD/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/AMD-SD/asset/mini_test_masks.png" width="1024" height="auto"><br>
<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/AMD-SD/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for  AMD-SD  Images of 570x380 pixels</b><br>
As shown below, the inferred masks predicted by our segmentation model trained by the dataset appear similar to the ground truth masks.
<br>
<b>rgb_map = {SRF:red, PED:blue, IRF:green, yellow, IS/OS:mazenda}</b>
<br>
<br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/images/10040.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/masks/10040.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test_output/10040.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/images/10055.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/masks/10055.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test_output/10055.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/images/10291.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/masks/10291.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test_output/10291.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/images/10275.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/masks/10275.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test_output/10275.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/images/10013.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/masks/10013.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test_output/10013.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/images/10338.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test/masks/10338.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/AMD-SD/mini_test_output/10338.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
References
</h3>
<b>1. AMD-SD: An Optical Coherence Tomography Image Dataset for wet AMD Lesions Segmentation</b><br>
Yunwei Hu, Yundi Gao, Weihao Gao, Wenbin Luo, Zhongyi Yang, Fen Xiong, Zidan Chen,<br>
 Yucai Lin, Xinjing Xia, Xiaolong Yin, Yan Deng, Lan Ma & Guodong Li<br>
<a href="https://www.nature.com/articles/s41597-024-03844-6">
https://www.nature.com/articles/s41597-024-03844-6
</a>
<br>
<br>
<b>2. TensorFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br>
<br>
