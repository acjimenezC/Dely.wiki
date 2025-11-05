# 2. System design

## 2.1 deployment diagram
<img width="3186" height="789" alt="diagrama diagrama" src="https://github.com/user-attachments/assets/bc667972-2dcf-4d16-b70e-55dff4f7800b" />

deploment diagram [diagramadespliguege.pdf](https://github.com/user-attachments/files/22213006/diagramadespliguege.pdf)

## 2.2. Component Diagram 
---
<img width="741" height="551" alt="diagramaDeComponentes2 drawio" src="https://github.com/user-attachments/assets/aeaa439d-ce40-4027-a668-a50174253aa0" />

## 2.3. Data Model

<img width="1030" height="636" alt="MySQL_demo_physical_data_model-2025-09-05_16-54" src="https://github.com/user-attachments/assets/659aae0e-8692-4670-86af-73a93662ed6d" />

## 3. Usability analysis

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
|------------------------|------------------------------|---------------------------------------|
| The restaurant registration by email works, but the form doesn’t clearly indicate when a required field is missing. | Add real-time validation messages and visual indicators for incomplete fields. | No |
| The page loads quickly, but the location map takes a few seconds to display. | Optimize the map component loading (e.g., preloading scripts or using lazy loading). | No |
| The menu section is clear, but there’s no way to filter by food type or price. | Implement interactive filters (e.g., “fast food”, “drinks”, “desserts”). | No |
| New restaurant notifications appear correctly but are too subtle and easy to miss. | Make notifications more visible, with an animated icon or popup alert. | Yes |
| The restaurant visit analysis shows useful charts, but there’s no explanation for each metric. | Add labels or tooltips explaining “unique visits”, “menu clicks”, etc. | No |
