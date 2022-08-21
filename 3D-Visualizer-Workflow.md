# 3D visualizer
We developed an open-source web-based multidimensional 3D visualizer to visualize the 3D nature of imaging obtained from confocal laser scanning and focused-ion beam electron microscopy modalities on any web browser.
In our 3D visualizer platform, we have implemented three distinct visualizers: 1). **3D (three-dimensional view)**, 2). **Tri-Planar (cross-sectional view)**, and 3). **MPR (orthogonal viewer)**. The 3D viewer is further separated into two viewers: i). **Volume** and ii). **Surface rendering**.

![vieww](https://user-images.githubusercontent.com/65744819/185785355-07693308-5bd8-44a6-b918-9b364a188d47.png)

## What types of input files does our 3D visualization platform accepts?
- As we all know, there is no data file format standardization in the microscope field, as there is in the medical industry, and our previous study discovered that there are more than dozens of file formats in the microscope field, and designing a visualizer for each file format is not viable. As a result, to reduce interoperability issues between scanners while also reducing proprietary issues within their file formats, we previously developed a conversion pipeline [1] that efficiently converts confocal laser scanning and focused ion beam electron microscope imaging modalities into **DICOM file standards**. Therefore, in a conclusion, our visualizer intakes a series of DICOM files.

![2](https://user-images.githubusercontent.com/65744819/185785534-4700c0e5-22e0-44a9-af84-c29b4c049ca9.png)





Reference:
1. Gupta, Yubraj, Carlos Costa, Eduardo Pinho, and Luís Bastião Silva. 2022. "DICOMization of Proprietary Files Obtained from Confocal, Whole-Slide, and FIB-SEM Microscope Scanners" Sensors 22, no. 6: 2322. https://doi.org/10.3390/s22062322