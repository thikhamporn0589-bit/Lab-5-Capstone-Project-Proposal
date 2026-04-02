# Lab-5-Capstone-Project-Proposal
#  Pandora-to-Earth: Spatial Suitability Modeling for Extreme Ecological Settlements in Thailand

---

## 1. Problem Statement

ประเทศไทยยังขาดแบบจำลองเชิงพื้นที่ที่สามารถประเมิน “พื้นที่ตั้งถิ่นฐานสำหรับกลุ่มประชากรหรือสิ่งมีชีวิตที่มีเงื่อนไขทางนิเวศวิทยาเฉพาะ” ได้อย่างเป็นระบบ โดยเฉพาะในบริบทของการเปลี่ยนแปลงสภาพภูมิอากาศและการย้ายถิ่นฐาน

โครงการนี้มุ่งประเมิน **พื้นที่ที่เหมาะสมในประเทศไทย (ปี 2020–2023)** สำหรับกลุ่มประชากรสมมติที่ต้องการเงื่อนไขเฉพาะ ได้แก่ ความเขียวของพืชพรรณ ความชื้น ความสูง และการใช้ที่ดิน โดยใช้ข้อมูล Remote Sensing และ GIS

ความสำคัญของโครงการคือการสร้าง **โมเดลต้นแบบ (prototype model)** ที่สามารถปรับใช้กับปัญหาจริง เช่น การจัดหาพื้นที่รองรับ climate refugees หรือการกำหนดเขตอนุรักษ์

---

## 2. Research Questions

### RQ1: Where are the most suitable areas in Thailand for extreme ecological settlement?

* **Data**

  * NDVI (Sentinel-2)
  * DEM (SRTM)
  * Rainfall (CHIRPS)
  * Land Cover (ESA WorldCover)

* **Method**

  * Data normalization (0–1 scaling)
  * Weighted Overlay (MCDA)
  * Resolution: 100–500 m

---

### RQ2: How large are the contiguous suitable areas that meet minimum habitat size thresholds?

* **Data**

  * Suitability map (จาก RQ1)

* **Method**

  * Thresholding (e.g. suitability > 0.7)
  * Connected component analysis
  * Area calculation (km²)

---

### RQ3: How sensitive is the suitability result to different weighting schemes?

* **Data**

  * All environmental layers

* **Method**

  * Weight variation (±10–20%)
  * Comparative analysis

---

## 3. Data Inventory (Tested in GEE)

| Dataset           | Source           | Used for | Limitation              |
| ----------------- | ---------------- | -------- | ----------------------- |
| Sentinel-2 NDVI   | COPERNICUS/S2_SR | RQ1      | Cloud contamination     |
| SRTM DEM          | USGS/SRTMGL1_003 | RQ1      | 30m resolution          |
| CHIRPS Rainfall   | UCSB-CHG/CHIRPS  | RQ1      | Temporal averaging      |
| ESA WorldCover    | ESA/WorldCover   | RQ1      | Classification accuracy |
| Thailand Boundary | FAO GAUL         | All      | Coarse boundary         |

All datasets were tested and successfully processed in Google Earth Engine.

---

## 4.Methodology

### Step 1: Data Preprocessing

* Filter temporal range (2020–2023)
* Clip to Thailand boundary
* Apply cloud masking (Sentinel-2)
* Compute NDVI
* Resample to common resolution
* Normalize all layers (0–1)

---

### Step 2: Multi-Criteria Decision Analysis (MCDA)

Weighted overlay is applied:

* NDVI = 0.30
* Rainfall = 0.25
* Land Cover = 0.25
* DEM = 0.20

Suitability score is calculated as:

> Suitability = Σ (weight × normalized factor)

---

### Step 3: Thresholding & Filtering

* Apply threshold (e.g. > 0.7)
* Remove small isolated patches
* Extract contiguous suitable regions

---

### Step 4: Area Analysis

* Convert pixel count to km²
* Identify large continuous suitable zones

---

### Step 5: Validation

* Compare with known forest and ecological areas
* Perform sensitivity analysis on weights

---

### Step 6: Output

* Suitability map (GeoTIFF)
* Binary suitability map
* Vector polygons of suitable zones

---

## 5.Feasibility & Risk Assessment

### Risk 1: Cloud cover in Sentinel-2

* **Mitigation:** Median composite + cloud masking

### Risk 2: Different spatial resolutions

* **Mitigation:** Resample to common scale (100–500 m)

### Risk 3: Computational limits (GEE memory)

* **Mitigation:** Increase scale / use bestEffort

### Risk 4: Weight subjectivity

* **Mitigation:** Sensitivity analysis

---

## Scope Reduction Strategy

If project scope must be reduced by 50%:

* Remove: RQ3 (sensitivity analysis)
* Keep core:

  * Suitability modeling (MCDA)
  * Area extraction

---

## Related Work

This project builds upon:

* Habitat suitability modeling
* GIS-based decision support systems

Key contribution:

* Applies **extreme ecological constraints (fictional-inspired)** to real-world spatial analysis

---

## End Users

* Urban planners
* Environmental agencies
* Disaster management units
* GIS researchers
* Media and creative industries

---

## Summary

This project develops a spatial model to identify areas in Thailand suitable for extreme ecological conditions using satellite data and MCDA.

The result is a flexible geospatial framework that can be adapted for real-world applications such as climate migration planning and environmental conservation.

---
## 🔍 Additional Considerations

### 1. ถ้าต้องลด Scope ของโครงการลง 50%

หากจำเป็นต้องลดขอบเขตโครงการลง จะตัดส่วน **RQ3 (sensitivity analysis)** ออกก่อน เนื่องจากเป็นการวิเคราะห์เชิงลึกเพิ่มเติม ไม่ใช่แกนหลักของโมเดล

**Core ที่ต้องรักษาไว้:**

* การสร้าง Suitability Map ด้วย MCDA
* การคัดเลือกพื้นที่ที่เหมาะสม (thresholding)
* การวิเคราะห์ขนาดพื้นที่ (area analysis)

เหตุผล: ส่วนนี้คือ “หัวใจของโครงการ” ที่ตอบคำถามหลักได้โดยตรง

---

### 2. มีโครงการหรือ Paper ใดที่คล้ายกันหรือไม่ และต่างอย่างไร?

มีงานวิจัยจำนวนมากที่ใช้ **Habitat Suitability Modeling (HSM)** และ **Multi-Criteria Decision Analysis (MCDA)** เพื่อประเมินพื้นที่เหมาะสม เช่น งานด้านการอนุรักษ์สัตว์ป่า หรือการวางผังเมือง

อย่างไรก็ตาม โครงการนี้มีความแตกต่างคือ:

* ใช้ **แนวคิดเงื่อนไขสุดขั้ว (extreme ecological conditions)** แทนการศึกษาสิ่งมีชีวิตจริง
* ออกแบบเป็น **โมเดลต้นแบบ (prototype model)** ที่สามารถปรับ parameter ได้
* เชื่อมโยง **concept เชิงสร้างสรรค์ → การใช้งานจริง** เช่น climate migration

ดังนั้น ผลลัพธ์ไม่ใช่แค่แผนที่ แต่เป็น “framework ที่นำไปต่อยอดได้”

---

### 3. ใครคือ End-user และใช้ทำอะไรจริง?

**End-users หลัก:**

* นักผังเมือง (Urban planners)
* หน่วยงานรัฐด้านสิ่งแวดล้อม
* นักวิจัย GIS / Remote Sensing
* หน่วยงานจัดการภัยพิบัติ

**การใช้งานจริง:**

* ใช้ระบุ “พื้นที่เหมาะสม” สำหรับการย้ายถิ่นฐาน
* ใช้กำหนดเขตอนุรักษ์หรือ buffer zone
* ใช้เป็น decision-support tool ในการวางแผนเชิงพื้นที่
* ใช้เป็นฐานข้อมูลในการวิเคราะห์ scenario อนาคต (climate change)

สรุป: โมเดลนี้ทำหน้าที่เป็น **เครื่องมือช่วยตัดสินใจ (decision-support system)** มากกว่าการเป็นเพียงแผนที่ทั่วไป

---
