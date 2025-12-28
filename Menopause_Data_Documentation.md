# Menopause Binary Prediction Dataset

**File name:** `menopause_dataset.csv`  
**Rows:** 1,500 (synthetic individuals)  
**Columns:** 15 (14 features + 1 binary target)  

This dataset contains **synthetic** health, lifestyle, and menstrual data for women aged 40–65 years, created for machine‑learning models that predict whether a person has **reached menopause (yes/no)**. It is generated using statistical modeling to mimic realistic medical patterns described in menopause literature (age–hormone relationships, menstrual changes, etc.) [web:84][web:91].  

The target variable is:

- `menopause_reached`  
  - `0` = Not yet menopausal (includes premenopausal and perimenopausal stages)  
  - `1` = Postmenopausal (menopause completed)  

---

## Columns and Definitions

### 1. `age`
- **Type:** float (years)  
- **Range:** 40–65  
- **Meaning:** Current age of the individual. Menopause usually occurs around age 45–55, so age is a primary predictor of menopausal status [web:91].  

### 2. `bmi`
- **Type:** float (kg/m²)  
- **Range:** ~18–45  
- **Meaning:** Body Mass Index. Higher BMI is modestly associated with later menopause and influences metabolic and cardiovascular risk after menopause [web:84].  

### 3. `smoking_status`
- **Type:** categorical (`"Never"`, `"Former"`, `"Current"`)  
- **Meaning:** Smoking behavior. Current and former smoking are linked to earlier menopause onset by about 1–2 years on average [web:87].  

### 4. `age_at_menarche`
- **Type:** float (years)  
- **Range:** ~9–17  
- **Meaning:** Age at first menstrual period. Part of reproductive history; earlier or later menarche can slightly shift age at natural menopause [web:84].  

### 5. `num_pregnancies`
- **Type:** integer (count)  
- **Range:** 0–8  
- **Meaning:** Total lifetime pregnancies (including miscarriages). Number of pregnancies is often considered when modeling reproductive lifespan [web:91].  

### 6. `FSH_mIU_mL`
- **Type:** float (mIU/mL)  
- **Range:** ~2–150  
- **Meaning:** Follicle Stimulating Hormone level. FSH rises as ovarian function declines; high FSH is a major biochemical marker of menopause [web:91].  

### 7. `LH_mIU_mL`
- **Type:** float (mIU/mL)  
- **Range:** ~2–120  
- **Meaning:** Luteinizing Hormone level. LH typically increases during the menopausal transition alongside FSH [web:84].  

### 8. `estradiol_pg_mL`
- **Type:** float (pg/mL)  
- **Range:** ~5–400  
- **Meaning:** Estradiol (estrogen) level. Estradiol declines in the perimenopausal period and remains low after menopause [web:91].  

### 9. `sleep_hours_avg`
- **Type:** float (hours/night)  
- **Range:** ~4–10  
- **Meaning:** Average nightly sleep duration. Sleep disturbance is a common menopausal symptom and may correlate with transition stage [web:88].  

### 10. `exercise_minutes_per_week`
- **Type:** float (minutes/week)  
- **Range:** ~0–600  
- **Meaning:** Total weekly moderate–vigorous physical activity. Physical activity affects cardiovascular and bone health around menopause [web:84].  

### 11. `stress_level_1to10`
- **Type:** float (1–10 scale)  
- **Meaning:** Self‑reported stress level (1 = very low, 10 = extremely high). Stress can worsen menopausal symptoms such as sleep and mood problems [web:88].  

### 12. `systolic_bp`
- **Type:** float (mmHg)  
- **Range:** ~90–180  
- **Meaning:** Systolic blood pressure. Cardiovascular risk increases after menopause, so BP is a relevant clinical feature [web:91].  

### 13. `vitamin_D_ng_mL`
- **Type:** float (ng/mL)  
- **Range:** ~10–80  
- **Meaning:** Serum 25‑hydroxyvitamin D level. Important for bone health; low levels are common in midlife women and postmenopausal osteoporosis [web:84].  

### 14. `periods_last_12_months`
- **Type:** integer (count)  
- **Range:** 0–13  
- **Meaning:** Number of menstrual periods in the last 12 months.  
  - Higher counts → regular cycles (not menopausal)  
  - Very low counts (0–2) → possible menopause if bleeding absent for 12 months [web:91].  

### 15. `menopause_reached`  *(target)*
- **Type:** integer (binary class)  
- **Values:**  
  - `0` = Not menopausal (premenopausal or perimenopausal)  
  - `1` = Postmenopausal  
- **Meaning:** Indicates whether menopause has been completed (defined as ≥12 months with no period, aligned with standard clinical definitions) [web:91].  

---

## Intended Use

- **Task:** Binary classification – predict `menopause_reached` from the 14 input features.  
- **Suitable models:** Logistic regression, Random Forest, Gradient Boosting, SVM, simple neural networks.  
- **Recommended split:** 70–80% train, 20–30% test, with cross‑validation for robust evaluation [web:80].  

---

## Important Notes

- The dataset is **synthetic** and does **not contain real patient data**. It was generated using probabilistic modeling to preserve realistic relationships between age, hormones, menstrual patterns, and menopause status while avoiding direct copying of any real records [web:80].  
- It is appropriate for **learning, prototyping, and benchmarking models**, but any model trained on this data should be validated on real clinical data before use in healthcare decisions [web:80][web:91].  

