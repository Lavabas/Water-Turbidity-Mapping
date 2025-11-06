# Water Turbidity Mapping over Hikkaduwa Lake, Sri Lanka using Sentinel-2 & Python API
## Overview
This project estimates and visualizes **water turbidity variations** over **Hikkaduwa Lake**, a coastal wetland ecosystem in southern Sri Lanka.  
Turbidity refers to the **cloudiness or haziness of water** caused by suspended sediments, organic matter, or algal growth, a key indicator of water quality and ecosystem health.

Hikkaduwa Lake was selected for this analysis due to its **proximity to the river mouth**, where **sediment inflows, nutrient loading, and runoff** from upstream areas can significantly influence water clarity.  
Studying turbidity near the river mouth helps identify **sediment accumulation zones**, **pollution inflows**, and **seasonal changes** linked to rainfall and human activity.


## Objective
To compute and visualize the **Normalized Difference Turbidity Index (NDTI)** using **Sentinel-2 imagery** and the **Google Earth Engine Python API**, assessing monthly turbidity dynamics for 2024–2025.

### Monthly Water Turbidity Variation over Hikkaduwa Lake (2024)
<img width="1706" height="590" alt="image" src="https://github.com/user-attachments/assets/487578b5-560c-4039-901a-33cb11239665" />

## Methodology

### 1. Data Sources
- **Satellite:** Sentinel-2 Level-2A (Surface Reflectance)  
- **Cloud Mask:** Sentinel-2 Cloud Probability  
- **Period:** January 2024 – December 2024  
- **Region of Interest:** Hikkaduwa Lake, Sri Lanka

## 2. Tools and Libraries
- **Google Earth Engine (Python API)** – Image processing and data retrieval  
- **geemap** – Interactive map visualization  
- **xee** – Access Earth Engine datasets as `xarray` objects  
- **xarray** – Time-series aggregation and analysis  
- **Matplotlib** – Visualization and plotting  

### 3. Processing Workflow
1. **Cloud Masking**  
   Cloud probability > 20% pixels were removed for high-quality observations.  
2. **Water Masking**  
   The **Normalized Difference Water Index (NDWI)** was used to extract open-water pixels (`NDWI > 0.1`).  
3. **Turbidity Calculation**  
   The **Normalized Difference Turbidity Index (NDTI)** was computed as:  
   \[
   NDTI = \frac{(B4 - B3)}{(B4 + B3)}
   \]
   where  
   - **B4:** Red band (sensitive to sediment and turbidity)  
   - **B3:** Green band (sensitive to clear water reflectance)
4. **Temporal Aggregation**  
   Monthly maximum composites were generated to capture peak turbidity conditions.  
5. **Visualization and Export**  
   Monthly turbidity maps were visualized and the mean NDTI values were exported to a CSV file.


## 🧭 Visualization and Color Interpretation

The **turbidity maps** were visualized using the `coolwarm` colormap:

| Color | Meaning | Description |
|:------:|:--------|:------------|
| 🔵 **Blue shades** | **Low turbidity** | Clear water, low suspended matter, often in central or open-lake areas. |
| 🔴 **Red shades** | **High turbidity** | Sediment-rich or polluted water, typically near the **river mouth** or after rainfall events. |

Each monthly panel displays the spatial variation of turbidity, enabling time-series analysis of seasonal patterns across 2024–2025.


## 📊 Key Components of the Analysis
- Sentinel-2 based NDWI and NDTI computation  
- Cloud and water masking  
- Monthly aggregation and visualization  
- Statistical export of mean turbidity trends  


## Insights
- **High turbidity zones** occur near the **river inflow**, confirming strong sediment and nutrient transport.  
- **Seasonal peaks** correspond to monsoonal periods, showing the influence of rainfall and catchment runoff.  
- Continuous monitoring of NDTI supports **water quality management**, **pollution tracking**, and **ecosystem protection** in Hikkaduwa Lake.









## 🗒️ Notes
- The **NDTI** provides *relative* turbidity levels, not absolute NTU values.  
- Cloud masking thresholds (20%) and NDWI thresholds (0.1) can be tuned for local conditions.  
- Combining turbidity with **chlorophyll** and **surface temperature indices** could enhance water-quality interpretation.



