# RADDI 514 assignments

Assignments for RADDI 514, Image Processing & Analysis in Diagnostic Imaging, University of Alberta (Fall 2025). Each one is a Jupyter notebook written for Google Colab.

| # | Topic | Approach | Folder |
|---|---|---|---|
| 1 | Image enhancement: infant hip ultrasound and an echocardiography slice | Laplacian of Gaussian and CLAHE, written from scratch and compared with OpenCV | [assignment1-image-enhancement](assignment1-image-enhancement) (with report) |
| 2 | Left ventricle segmentation on one short-axis MR slice | Otsu threshold with morphology, and an active contour | [assignment2-lv-segmentation](assignment2-lv-segmentation) |
| 3 | Left ventricle segmentation with deep learning | Three U-Net variants in PyTorch | [assignment3-unet-segmentation](assignment3-unet-segmentation) |
| 4 | Registration-based segmentation from end-diastole to end-systole | B-spline registration in SimpleITK with two similarity metrics | [assignment4-image-registration](assignment4-image-registration) |

## Run

Open a notebook in Colab and put the course data in your Google Drive:

```
MyDrive/
├── assignment1_data/     hip and heart images with their masks
├── assignment2_data/     MRI.png, InitialMask.png, GT.png
├── lv_deeplearning/      Assignment 3
│   ├── training/         .dcm images and .png masks together
│   └── test/             .dcm images, with the masks from test/GT copied in beside them
└── assignment4_data/     DICOM/, ManualLabel/, GroundTruth/
```

Colab already has most of the packages. To run elsewhere, install `requirements.txt`, remove the `google.colab` lines and change the `/content/drive/MyDrive/...` paths.

The course data and handouts are not included.
