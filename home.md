<img src="https://github.com/gtaberna/mrtim/blob/master/logo/mrtim_logo.png" alt="MR-TIM_logo" width="300"/>

<br />**MR-TIM: MR-based head tissue modelling - USER GUIDE** \
**----------------------------------------------------------**

MR-TIM is open source MATLAB software for whole-head tissue modelling of T1-weighted structural magnetic resonance (MR) images in 12 classes:
* brain gray matter (GM)
* cerebellar GM
* brain white matter (WM)
* cerebellar WM
* brainstem
* cerebrospinal fluid (CSF)
* spongy bone
* compact bone
* muscle
* fat
* eyes
* skin

<img src="https://github.com/gtaberna/mrtim/blob/master/user_manual/mrtim_segm.png" alt="MR-TIM_segmentation" width="800"/>


## Software requirements

MR-TIM requires MATLAB 2016b (MathWorks, [download here](https://www.mathworks.com/products/matlab.html)) or later versions. \
It is intended as a toolbox for SPM12 software package ([download here](http://www.fil.ion.ucl.ac.uk/spm/software/spm12)).

## Installation and initialization
You can download the latest version of MR-TIM from Github ([here](https://github.com/gtaberna/mrtim)) or from NITRC repository ([here](https://www.nitrc.org/projects/mr-tim)).

Unzip *MRTIM* folder, if needed, then copy it in the toolbox folder of SPM (*../spm12/toolbox*). \
Done! You can now run MR-TIM.

Open MATLAB and get sure that SPM folder (with subfolders) is added to the path. \
Now simply write `mrtim` on the command line and these windows will appear:

<img src="https://github.com/gtaberna/mrtim/blob/master/user_manual/mrtim_win.png" alt="MR-TIM_segmentation" width="800"/>

