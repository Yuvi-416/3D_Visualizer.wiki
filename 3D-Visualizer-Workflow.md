# 3D visualizer
We developed an open-source web-based multidimensional 3D visualizer to visualize the 3D nature of imaging obtained from confocal laser scanning and focused-ion beam electron microscopy modalities on any web browser.
In our 3D visualizer platform, we have implemented three distinct visualizers: 1). **3D (three-dimensional view)**, 2). **Tri-Planar (cross-sectional view)**, and 3). **MPR (orthogonal viewer)**. The 3D viewer is further separated into two viewers: i). **Volume** and ii). **Surface rendering**.

![vieww](https://user-images.githubusercontent.com/65744819/185785355-07693308-5bd8-44a6-b918-9b364a188d47.png)
   Figure 1: Three-channel CLSM image is rendered into a volume using a volume rendering algorithm.

## What types of input files does our 3D visualization platform accepts?
- As we all know, there is no data file format standardization in the microscope field, as there is in the medical industry, and our previous study discovered that there are more than dozens of file formats in the microscope field, and designing a visualizer for each file format is not viable. As a result, to reduce interoperability issues between scanners while also reducing proprietary issues within their file formats, we previously developed a conversion pipeline [1] that efficiently converts confocal laser scanning and focused ion beam electron microscope imaging modalities into **DICOM file standards**. Therefore, in a conclusion, our visualizer intakes a series of DICOM files as input.

Note: It is now possible to view images with file extensions such as .dcm, .tif, .tiff, .nii, .bmp, .nrrd, .mha, .jpg, .png, and others.

![2](https://user-images.githubusercontent.com/65744819/185785534-4700c0e5-22e0-44a9-af84-c29b4c049ca9.png)
   Figure 2: Shows the process of file conversion between raw and DICOM.

## How to use our 3D visualizer to visualize microscope imaging modalities data in 3D?
- Below you will find the steps about how to use it:
  1. ### RAW to DICOM, TIf, NRRD, and others: 
     - At the very first step, the user needs to convert their raw data files into any abovementioned file formats if they are not already. There are open-source packages available to accomplish this, such as the **OME-Bioformats** library, which can read microscope imaging raw data files, and the **Pydicom** library, which can read/write DICOM files or the user can user other libraries or packages.
  
  2. ### Selection of the viewer:
     - Secondly, before uploading files/folders into the system, users must determine how or which viewer they wish to use to visualize their data. Three viewers are provided, each with its unique input intake functions and visualization features. When using the 3D viewer, users may upload several files by manually entering numbers in the **select the number of inputs field** or spinning the wheel, but in the case of tri-planar and MPR viewers, users are allowed to upload only one file/folder at a time.
     
     ### For example, to utilize a volume rendering viewer, follow these steps:
         
        - First, choose the 3D option (if the 3D option is selected then the other two tri-planar and MPR options will be disabled).

          ![3D-1](https://user-images.githubusercontent.com/65744819/185787322-ab5cb26f-2fa1-42ab-8f58-e7d020d81f8f.png)
           
        - In the second step, select volume rendering instead of surface since we will be visualizing our data in 3D volume space in this example.
     
          ![vol-1](https://user-images.githubusercontent.com/65744819/185787477-2f3b5e6b-5902-4df6-bf60-dad90a6110a1.png)
    
        - In the third step, load the image files. For example, if you have a four-channel CLSM image, first you need to split it into four color channels and save each channel in a separate folder. Likewise, you will have four folders with four channel files and later load them one by one. It does not matter whether the images are a sequence of images or already 3D data.

        - By following the above steps, now we will visualize a four-channel CLSM image in a volume rendering viewer.
           
            ![C3H_section_09_sur](https://user-images.githubusercontent.com/65744819/188279711-42e00339-1b73-4ec2-8b46-b996af379ccb.png)

            Figure 3: Four-channel CLSM image is rendered into a volume using a volume rendering algorithm.
            
           Likewise, the user can follow the same above-described steps to visualise their data in the surface, tri-planar, and MPR viewer.
  

  3. ### Features: 
           
     - **Volume rendering** viewer consists of four features: Image visibility on/off, opacity slider, sample distance slider, and colour.
     
     ![vol-11](https://user-images.githubusercontent.com/65744819/185789777-b305df7f-c050-4805-b6f8-944d79376754.png)

     - **Surface rendering** viewer consists of four features: Image visibility on/off, opacity slider, Iso-value slider, and colour.
     
     ![Screenshot from 2022-08-21 13-52-47](https://user-images.githubusercontent.com/65744819/185789783-f7d40cec-e23c-4fec-a946-325658667376.png)
           
     - **Tri-Planar viewer** consists of the following features: (XY, XZ, and YZ) slice slider, colour level/window slider, and mouse selector (rotate, pan, zoom).
     
     ![Screenshot from 2022-08-21 14-02-40](https://user-images.githubusercontent.com/65744819/185789931-7f8eec25-5014-4407-9405-9967a8cb888d.png)

     - **Multi-planar reconstruction** consists of the following features:
 
     ![Screenshot from 2022-08-21 14-04-58](https://user-images.githubusercontent.com/65744819/185790039-6fc82da0-2d9f-44ae-b3d6-6b3a4a1bdf4d.png)

     - **Region of interest clipping** features: This feature will work with both volume and surface rendering viewers.
     
     ![Screenshot from 2022-08-21 14-32-14](https://user-images.githubusercontent.com/65744819/185791038-d60435b2-639b-42d8-8320-5f22bf4b0734.png)
    
     - **Z-voxel dimension scaling factor** features: This feature is still in the **experiment phase**, and for now it will only work with **one stack of the image**. However, the output might not be satisfying.

     ![Screenshot from 2022-08-21 14-34-02](https://user-images.githubusercontent.com/65744819/185791113-fc06a584-f8ad-4df6-8d45-124f11607504.png)

  4. ### Some screenshots of the visualizer while visualizing random DICOM data:

![sc2](https://user-images.githubusercontent.com/65744819/185790723-019268f9-9500-41d0-a910-c5e796c40f44.png)
 Figure 4: Two-channel CLSM image is rendered into a volume using a volume rendering algorithm.

![sc3](https://user-images.githubusercontent.com/65744819/185790755-7e6f6fd0-bc90-4a4a-aab2-f7b7e21783e7.png)
 Figure 5: Two-channel CLSM image is rendered into a surface using a surface rendering algorithm.

![sc1](https://user-images.githubusercontent.com/65744819/185790805-3aef4082-5164-470e-9f57-10f1b63c66c8.png)
Figure 6: CT trauma image is rendered into volume rendering.

![Screenshot from 2022-08-21 14-21-09](https://user-images.githubusercontent.com/65744819/185790813-25b5d38f-7d87-49d2-a2ef-1938912fe155.png)
Figure 7: MRI brain image is rendered into volume rendering.

![scr78](https://user-images.githubusercontent.com/65744819/185790894-e577f7e8-2c87-495f-8714-66539875bf0b.png)
Figure 8: CT image is rendered into surface rendering.

![scr5](https://user-images.githubusercontent.com/65744819/185790920-2fa82fe1-1cbc-4f5e-99a0-2d6f43b32f4f.png)
Figure 9: FIB-SEM microscope image is rendered into a tri-planar viewer.

![scr6](https://user-images.githubusercontent.com/65744819/185790932-8516b9c5-d731-457a-8b85-876705e226d6.png)
Figure 10: FIB-SEM microscope image is rendered into an MPR viewer.

![Screenshot from 2022-08-21 14-19-31](https://user-images.githubusercontent.com/65744819/185790946-e47a8139-4eb4-4f7b-955c-9f063a946a49.png)
Figure 11: MRI brain image is rendered into an MPR viewer.

Reference:
1. Gupta, Yubraj, Carlos Costa, Eduardo Pinho, and Luís Bastião Silva. 2022. "DICOMization of Proprietary Files Obtained from Confocal, Whole-Slide, and FIB-SEM Microscope Scanners" Sensors 22, no. 6: 2322. https://doi.org/10.3390/s22062322
2. Y. Gupta, R. E. D. Guerrero, C. Costa, R. Jesus, E. Pinho and L. A. Bastião Silva, "Interactive Web-based 3D Viewer for Multidimensional Microscope Imaging Modalities," 2022 26th International Conference Information Visualisation (IV), Vienna, Austria, 2022, pp. 379-384, https://doi.org/10.1109/IV56949.2022.00069
3. Gupta Y, Costa C, Pinho E, A. Bastião Silva L, Heintzmann R (2022) IMAGE-IN: Interactive web-based multidimensional 3D visualizer for multi-modal microscopy images. PLOS ONE 17(12): e0279825. https://doi.org/10.1371/journal.pone.0279825