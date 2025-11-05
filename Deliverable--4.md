## 1. Project requirements

| Requirement identifier | Requirement Description | Developed (Yes / No) | Sprint |
|-------------------------|--------------------------|----------------------|---------|
| FR-01 | The system shall provide the user with the ability to register by entering a unique username, an email address, and a password. | Yes | Sprint 1 |
| FR-02 | The system will validate the user's credentials during login and provide access to all available activities. Otherwise, it will only allow viewing of the page. | Yes | Sprint 1 |
| FR-03 | The system shall provide the user with the ability to edit their personal profile, including a profile picture, a bio, and contact preferences. | Yes | Sprint 2 |
| FR-04 | The system shall provide the user with the ability to recover their account via password reset functionality using the registered email. | Yes | Sprint 2 |
| FR-05 | The system shall provide the user with the ability to log out from any page where they are authenticated. | Yes | Sprint 1 |
| FR-06 | The system shall display a list of restaurants including name, cuisine type, average rating, and a thumbnail image. | Yes | Sprint 2 |
| FR-07 | The system shall provide the user with the ability to filter restaurants by location, food category, and rating. | Yes | Sprint 3 |
| FR-08 | The system shall provide the user with the ability to search for restaurants using a search bar with name-based autocomplete. | Yes | Sprint 3 |
| FR-09 | The system shall display a detailed restaurant profile including name, description, address, photos, reviews, and available promotions. | Yes | Sprint 3 |
| FR-10 | The system shall provide the user with the ability to submit a review including a rating between 1 and 5 stars and a comment. | Yes | Sprint 3 |
| FR-11 | The system shall provide the user with the ability to edit or delete their own reviews. | Yes | Sprint 4 |
| FR-12 | The system shall calculate and display the average rating of each restaurant based on submitted user reviews. | Yes | Sprint 4 |
| FR-13 | After a valid review submission, the system shall assign points to the user. | Yes | Sprint 4 |
| FR-14 | The system shall provide the user with the ability to view their current points and the history of point-earning actions. | Yes | Sprint 4 |
| FR-15 | The system shall provide the user with the ability to redeem their points for available discounts offered by participating restaurants. | Yes | Sprint 4 |
| FR-16 | The system team shall manage restaurant registration, including data entry, menu upload, and restaurant updates. (Modified: now handled by developers instead of owners) | Yes | Sprint 4 |
| FR-17 | The system shall display analytics including number of views, reviews, and rating trends for internal management. | Yes | Sprint 4 |
| FR-18 | The system shall suggest restaurants to the user based on location and previous interactions. | Yes | Sprint 4 |
| FR-19 | The system shall display all pages correctly on mobile phones, tablets, and desktop browsers without losing access to any main features. | Yes | Sprint 4 |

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
