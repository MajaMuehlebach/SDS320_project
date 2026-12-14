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
│   ├── 01a1_general_vexcel_download.ipynb  
│   ├── 01a2_vexcel_download_colab_allmend.ipynb  
│   ├── 01a3_vexcel_download_colab_kriens.ipynb  
│   ├── 01b_limited_vexcel_import.ipynb  
│   ├── 01c_loadScratch.ipynb  
│   ├── 01d_vector_data_acq.ipynb  
│   ├── 02a_raster_calculations.ipynb  
│   ├── 02b_ndvi_threshold_trials.ipynb  
│   ├── 02c1_semantic_training_data.ipynb  
│   ├── 02c2_semantic_training_data_colab_01_025.ipynb  
│   ├── 03a1_train_semantic_segm.ipynb  
│   ├── 03a2_train_semantic_segm_colab20ep.ipynb  
│   ├── 03a3_train_semantic_segm_colab30ep.ipynb  
│   ├── 03b2_infer_segm_colab_20ep.ipynb  
│   ├── 03b3_infer_segm_colab_allmend.ipynb  
│   └── 03b4_infer_segm_colab_kriens.ipynb  
└── results/  
    ├── figures/  
    ├── maps/  
    └── predictions/  

---
## How to run
environment setup and order of notebooks/scripts

---
## Results
summarise key result & link to important figures or outputs

---
## Limitations
important limitations, uncertainties, incomplete parts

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
Explain how the project code, figures or data may be reused if applicable
