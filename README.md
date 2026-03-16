**# Flexmap BB Alignment Analysis (MATLAB)**

MATLAB software for analyzing radiotherapy imaging data to evaluate the alignment between the radiation field center and a ball-bearing (BB) marker used for isocenter verification.
****

**## Overview**

This software processes `.his` images from the **iView imaging system** and computes the spatial displacement between the radiation-field center and the BB centre. The results help evaluate the calibration accuracy of Flexmap in radiotherapy systems.

**## Author**

**Ramine Ibrahim**

**## Features**

- Reads iView `.his` image files  
- Performs noise filtering and morphological image processing  
- Segments the BB marker and radiation field  
- Calculates object centroids and displacement  
- Evaluates Flexmap alignment accuracy


**## Requirements**

- MATLAB
- MATLAB Image Processing Toolbox  
- External function: `readHISfile()` (must be in MATLAB path)


**## Installation**

1. Clone or download the repository:

```bash
git clone https://github.com/yourusername/flexmap-bb-alignment.git

Open MATLAB and navigate to the project folder:

cd('path_to_project_folder')
Usage

Run the main script in MATLAB:

AlignBB4his_files

The script will process all .his files in the folder and display the results.

Input Data

.his images recorded with the iView imaging system

8 images per dataset (correct ordering required)

Example order:

G180 C-90
G180 C90
G270 C-90
G270 C90
G0 C-90
G0 C90
G90 C-90
G90 C90
Output

The program calculates:

BB displacement (mm)

Radiation field width

BB radius

Flexmap alignment evaluation

Stored in variables:

ball_lat_all   % lateral displacement
ball_long_all  % longitudinal displacement
ball_vert_all  % vertical displacement
Assumptions & Limitations

Image resolution: 1024 × 1024 pixels

Pixel size: 0.25 mm

Images must be correctly ordered

Segmentation assumes sufficient contrast between the BB and the radiation field

Citation


License

Released for academic and research purposes.
