# 🧠 Pandora-to-Earth: Spatial Suitability Modeling for Extreme Ecological Settlements in Thailand

---

## 1. Problem Statement

ประเทศไทยยังขาดแบบจำลองเชิงพื้นที่ที่สามารถใช้ในการระบุและประเมิน “พื้นที่ตั้งถิ่นฐานที่เหมาะสม” สำหรับกลุ่มประชากรหรือสิ่งมีชีวิตที่มีเงื่อนไขทางนิเวศวิทยาและภูมิประเทศเฉพาะได้อย่างเป็นระบบ โดยเฉพาะในบริบทของการเปลี่ยนแปลงสภาพภูมิอากาศ การขยายตัวของเมือง และการเปลี่ยนแปลงการใช้ที่ดิน

ปัญหานี้มีความสำคัญอย่างยิ่ง เนื่องจากการตัดสินใจเชิงพื้นที่ที่ขาดข้อมูลสนับสนุน อาจนำไปสู่การจัดสรรพื้นที่ที่ไม่เหมาะสม เช่น การกำหนดพื้นที่รองรับผู้ลี้ภัยทางสภาพภูมิอากาศที่ไม่สอดคล้องกับศักยภาพของพื้นที่ หรือการวางแผนอนุรักษ์ที่ไม่ตอบโจทย์ระบบนิเวศจริง

ดังนั้น โครงการนี้จึงมุ่งพัฒนา **แบบจำลองเชิงพื้นที่ต้นแบบ (prototype spatial model)** ที่สามารถประเมินความเหมาะสมของพื้นที่ภายใต้เงื่อนไขที่กำหนดได้อย่างยืดหยุ่น โดยสามารถปรับเปลี่ยนพารามิเตอร์เพื่อประยุกต์ใช้กับสถานการณ์จริง เช่น การวางแผนพื้นที่รองรับ climate refugees การกำหนดเขตอนุรักษ์ หรือการจัดการทรัพยากรเชิงพื้นที่

---

## 2. Research Questions

### RQ1: Where are the most suitable areas in Thailand for extreme ecological settlement?

* **Data**

  * NDVI (Sentinel-2)
  * DEM และ Slope (SRTM)
  * Rainfall (CHIRPS)
  * Land Cover (ESA WorldCover)

* **Method**

  * Data normalization (0–1)
  * Multi-Criteria Decision Analysis (MCDA)
  * Weighted Overlay
  * Resolution: 100–500 m

---

### RQ2: How large are the contiguous suitable areas that meet minimum habitat size thresholds?

* **Data**

  * Suitability map จาก RQ1

* **Method**

  * Thresholding (e.g. suitability > 0.7)
  * Connected Pixel Analysis
  * Area calculation (km²)

---

### RQ3: How sensitive is the suitability result to different weighting schemes?

* **Data**

  * All environmental layers

* **Method**

  * Weight variation (±10–20%)
  * Comparative analysis

---

## 3. Methodology

### Step 1: Data Preprocessing

* คัดเลือกข้อมูลช่วงปี 2020–2023
* Clip ข้อมูลให้ตรงกับขอบเขตประเทศไทย
* ทำ cloud masking (Sentinel-2)
* คำนวณ NDVI
* Resample ให้มี resolution เดียวกัน
* Normalize ข้อมูลทุก layer ให้อยู่ในช่วง 0–1

---

### Step 2: Multi-Criteria Decision Analysis (MCDA)

นำปัจจัยด้านสิ่งแวดล้อมมารวมกันโดยกำหนดน้ำหนัก เช่น:

* NDVI = 0.30
* Rainfall = 0.25
* Land Cover = 0.25
* DEM = 0.20

คำนวณค่า:

> Suitability = Σ (weight × normalized factor)

---

### Step 3: Carrying Capacity & Spatial Filtering

เพื่อให้ผลลัพธ์มีความสมจริงมากขึ้น มีการกำหนดเงื่อนไข:

* ค่า suitability ต้องมากกว่าค่าที่กำหนด (threshold)
* พื้นที่ต้องมีขนาดต่อเนื่องขั้นต่ำ (contiguous area)

ใช้วิธี:

* Connected Pixel Analysis
* การกรองพื้นที่ขนาดเล็กออก

---

### Step 4: Area Analysis

* แปลงจำนวนพิกเซลเป็นพื้นที่ (km²)
* ระบุพื้นที่ขนาดใหญ่ที่เหมาะสมจริง

---

### Step 5: Validation

* เปรียบเทียบกับพื้นที่ป่าจริงหรือพื้นที่เชิงนิเวศ
* ทดสอบ sensitivity ของน้ำหนัก

---

### Step 6: Output

* Suitability Map (Raster: GeoTIFF)
* Binary Map (เหมาะสม/ไม่เหมาะสม)
* Vector polygon ของพื้นที่ขนาดใหญ่

---

## 4. Data Inventory

| Dataset           | Source           | Used for | Limitation              |
| ----------------- | ---------------- | -------- | ----------------------- |
| Sentinel-2 NDVI   | COPERNICUS/S2_SR | RQ1      | Cloud contamination     |
| SRTM DEM          | USGS/SRTMGL1_003 | RQ1      | Resolution 30m          |
| CHIRPS Rainfall   | UCSB-CHG/CHIRPS  | RQ1      | Temporal averaging      |
| ESA WorldCover    | ESA/WorldCover   | RQ1      | Classification accuracy |
| Thailand Boundary | FAO GAUL         | All      | Coarse boundary         |

All datasets were tested in Google Earth Engine.

---

## 5. Feasibility & Risk Assessment

### Risk 1: Cloud cover สูง

* ใช้ median composite และ cloud masking

### Risk 2: ความละเอียดข้อมูลต่างกัน

* Resample ให้เป็น resolution เดียวกัน

### Risk 3: ข้อจำกัดด้าน computation (GEE)

* ใช้ scale ที่เหมาะสม หรือ bestEffort

### Risk 4: ความลำเอียงของน้ำหนัก

* ทำ sensitivity analysis

---

## 6. Scope Reduction Strategy

หากต้องลดขอบเขตโครงการลง:

* ตัด RQ3 (sensitivity analysis)

**Core ที่ต้องรักษา:**

* Suitability modeling (MCDA)
* Thresholding
* Area extraction

---

---



---

##Summary

โครงการนี้พัฒนาแบบจำลองเชิงพื้นที่โดยใช้ข้อมูลดาวเทียมและการวิเคราะห์แบบหลายเกณฑ์ เพื่อระบุพื้นที่ที่เหมาะสมต่อการตั้งถิ่นฐานภายใต้เงื่อนไขเฉพาะ

ผลลัพธ์ไม่ใช่เพียงแผนที่ แต่เป็น **framework ที่สามารถปรับใช้ได้จริง** สำหรับการวางแผนพื้นที่ การจัดการทรัพยากร และการรับมือกับการเปลี่ยนแปลงสภาพภูมิอากาศในอนาคต

---
