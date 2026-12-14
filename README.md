# Green roof detection by Semantic Segmentation in Lucerne
## SDS 320 Spatial Analytics Project, HS26

---
## Summary
This project investigates green roof detection by semantic segmentation in the city of Lucerne through a training from a combination of rasterized building polygons and NDVI-thresholds. The application on two different test areas revealed a promising model performance- However, several limitations in the reference labels could be the reason of a reduced detection accuracy.

---
## Research Question
 How accurately can green roof surfaces be identified using semantic segmentation of high-resolution Vexcel orthophotos in an urban area of Lucerne?
 
---
## Data Sources  
**Dataset name:** Vexcel Urban 3D  
**Provider:** Vexcel Data Program   
**URL or access route:** Vexcel API Access (https://vexceldata.com/university-access-program/), download via *01a1_general_vexcel_download.ipynb*; Quick View in Vexcel Viewer  
**Download date:** 11/11/2026  
**Spatial coverage:** city of Lucerne and closer suburbs (view in Vexcel Viewer)  
**Temporal coverage:** 10/08/2025 (date of acquisition)  
**Format:** GeoTIFF  
**Coordinate reference system:** downloaded as EPSG:2056  
**Licence:** According to the provider's terms of use for sample data, imagery is restricted to evaluation and non-commercial internal testing. Modification, publication and redistribution require prior written permission.   
**Can the data be shared publicly?** No, you need to apply for your own API token under *University access program* to be able to access the data. Also see under *Licence*  

---
## Methods
OSM building polygons and NDVI thresholds (0.1–0.25) were used to create a three-class reference mask: background (0), buildings (1), and vegetation on buildings (2). The orthophoto and mask were split into aligned 512 × 512-pixel tiles with 25% overlap using GeoAI. A semantic segmentation model was trained in Google Colab for 30 epochs (batch size 8). The best-performing model was tested on two areas, Allmend and Kriens, and evaluated using Intersection over Union (IoU) and visual comparisons with reference masks.

---
## Repository structure

The notebook files are ordered to topics with the first number. Depending on the subcategory of that topic they also carry a letter and depending on the version another number.  
In the beginning of each notebook there is a description on when to use the following notebook. Additionally, notebooks marked with *colab* in their name just represent the visualizations and runs from Google Colab.  

In general, the notebooks are ordered according to how one works through the SDS lifecycle, it should therefore be worked through in that order.

SDS320_project/  
├── README.md  
├── environment.yml  
├── .gitignore  
├── data/  
│   ├── README.md  
│   ├── raw/  
│   ├── processed/  
│   └── training/  
├── models/  
├── notebooks/  
└── results/  

---
## How to run
Specific spatial software packages are required for this project, they are all listed in the *environment.yml* file
For recreating this project, please open a new Anaconda prompt window and follow these steps:

Clone this environment:
> conda create --clone sdsproj-env --name sdsproj-env-clone

Activate the environment
> conda activate sdsproj-env-clone

Open Jupyter Lab or VS Code and run the scripts from top down to recreate the analysis process and HTML map

---
## Results
The model shows decreasing training and validation losses, indicating that the model learned successfully. However, there are certain limitations and instabilities in the model performance. Overall, the model seems to be able to detect most green roof surfaces, but tends to overestimate the coverage.  

Visualizations for the final model output (inference on test area) can be found under *results/figures/*

---
## Limitations
Important limitations of this project include:
- OSM building footprint spatial misalignments  
- Tree overlaps with roofs  
- OSM building footprints don't include roof angle, sloped roofs also showed high NDVI values and were detected as green roof areas  
- possibly non-optimal NDVI thresholding (too simplistic, including other factors would probably make the model more stable)
- in general uncertainty and dependency of the reference labels  

---
## AI use
AI (SDS320 Copilot) was used for the following:
-	To reflect on possible coding approaches and alternatives  
-	Debug code and explain error messages  
-	Reflecting on workflow choices  
-	Helping to understand method and outputs  
-	Improving readability in my own writing  
All AI-assisted content was reviewed and validated by me; the author of this text and I take full responsibility for it.

---
## Licence and citation
The project code and ideas may be used for further research, when acknowledging the source accordingly.