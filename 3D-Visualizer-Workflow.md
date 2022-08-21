# 3D visualizer
We developed an open-source web-based multidimensional 3D visualizer to visualize the 3D nature of imaging obtained from confocal laser scanning and focused-ion beam electron microscopy modalities on any web browser.
In our 3D visualizer platform, we have implemented three distinct visualizers: 1). **3D (three-dimensional view)**, 2). **Tri-Planar (cross-sectional view)**, and 3). **MPR (orthogonal viewer)**. The 3D viewer is further separated into two viewers: i). **Volume** and ii). **Surface rendering**.

![vieww](https://user-images.githubusercontent.com/65744819/185785355-07693308-5bd8-44a6-b918-9b364a188d47.png)

## What types of input files does our 3D visualization platform accepts?
- As we all know, there is no data file format standardization in the microscope field, as there is in the medical industry, and our previous study discovered that there are more than dozens of file formats in the microscope field, and designing a visualizer for each file format is not viable. As a result, to reduce interoperability issues between scanners while also reducing proprietary issues within their file formats, we previously developed a conversion pipeline [1] that efficiently converts confocal laser scanning and focused ion beam electron microscope imaging modalities into **DICOM file standards**. Therefore, in a conclusion, our visualizer intakes a series of DICOM files as input.

![2](https://user-images.githubusercontent.com/65744819/185785534-4700c0e5-22e0-44a9-af84-c29b4c049ca9.png)

## How to use our 3D visualizer to visualize microscope imaging modalities data in 3D?
- Below you will find the steps about how to use it:
  1. ### RAW to DICOM: 
     - At the very first step, the user needs to convert their raw data files into DICOM standard format if they are not already in DICOM format. There are open-source packages available to accomplish this, such as the **OME-Bioformats** library, which can read microscope imaging raw data files, and the **Pydicom** library, which can read/write DICOM files.
  
  2. ### Selection of the viewer:
     - Secondly, before uploading files/folders into the system, users must determine how or which viewer they wish to use to visualize their data. Three viewers are provided, each with its unique input intake functions and visualization features. When using the 3D viewer, users may upload several files by manually entering numbers in the **select the number of inputs field** or spinning the wheel, but in the case of tri-planar and MPR viewers, users are allowed to upload only one file/folder at a time.
     
     ### For example to use a volume rendering viewer the process will be:
         
        - First, select the 3D option (if the 3D option is selected then the other two tri-planar and MPR options will be disabled).

          ![3D-1](https://user-images.githubusercontent.com/65744819/185787322-ab5cb26f-2fa1-42ab-8f58-e7d020d81f8f.png)
        
        - In the second step, choose the volume rendering option instead of surface as in this example we are going to visualize our data in 3D volume space.
               
          ![vol-1](https://user-images.githubusercontent.com/65744819/185787477-2f3b5e6b-5902-4df6-bf60-dad90a6110a1.png)

        - In the third step, the user has to decide how many files/folders he/she wants to uploads (by default system always except one file and if the user uploads two files without increasing the **select the number of inputs field** to 2,3,..., then there will be an error in the promise).
              









Reference:
1. Gupta, Yubraj, Carlos Costa, Eduardo Pinho, and Luís Bastião Silva. 2022. "DICOMization of Proprietary Files Obtained from Confocal, Whole-Slide, and FIB-SEM Microscope Scanners" Sensors 22, no. 6: 2322. https://doi.org/10.3390/s22062322