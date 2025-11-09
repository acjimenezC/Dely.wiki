## 1. Project requirements

| Requirement identifier | Requirement Description | Developed (Yes / No) | Sprint |
|-------------------------|--------------------------|----------------------|---------|
| FR-01 | The system shall provide the user with the ability to register by entering a unique username, an email address, and a password. | Yes | Sprint 1 |
| FR-02 | The system will validate the user's credentials during login and provide access to all available activities. Otherwise, it will only allow viewing of the page. | Yes | Sprint 1 |
| FR-03 | The system shall provide the user with the ability to edit their personal profile, including a profile picture, a bio, and contact preferences. | Yes | Sprint 2 |
| FR-04 | The system shall provide the user with the ability to recover their account via password reset functionality using the registered email. | Yes | Sprint 2 |
| FR-05 | The system shall provide the user with the ability to log out from any page where they are authenticated. | Yes | Sprint 1 |
| FR-06 | The system shall display a list of restaurants including name, cuisine type, average rating, and a thumbnail image. | Yes | Sprint 2 |
| FR-07 | The system shall provide the user with the ability to filter restaurants by location, food category, and rating. | Yes | Sprint 3-2 |
| FR-08 | The system shall provide the user with the ability to search for restaurants using a search bar with name-based autocomplete. | Yes | Sprint 3-2 |
| FR-09 | The system shall display a detailed restaurant profile including name, description, address, photos, reviews, and available promotions. | Yes | Sprint 1 |
| FR-10 | The system shall provide the user with the ability to submit a review including a rating between 1 and 5 stars and a comment. | Yes | Sprint 2 |
| FR-11 | The system shall provide the user with the ability to edit or delete their own reviews. | Yes | Sprint 4 |
| FR-12 | The system shall calculate and display the average rating of each restaurant based on submitted user reviews. | Yes | Sprint 2 |
| FR-13 | After a valid review submission, the system shall assign points to the user. | Yes | Sprint 3 |
| FR-14 | The system shall provide the user with the ability to view their current points and the history of point-earning actions. | Yes | Sprint 3 |
| FR-15 | The system shall provide the user with the ability to redeem their points for available discounts offered by participating restaurants. | Yes | Sprint 3 |
| FR-16 | The system team shall manage restaurant registration, including data entry, menu upload, and restaurant updates. (Modified: now handled by developers instead of owners) | Yes | Sprint 4 |
| FR-17 | The system shall display analytics including number of views, reviews, and rating trends for internal management. | Yes | Sprint 4 |
| FR-18 | The system shall suggest restaurants to the user based on location and previous interactions. | Yes | Sprint 4 |
| FR-19 | The system shall display all pages correctly on mobile phones, tablets, and desktop browsers without losing access to any main features. | Yes | Sprint 4 |

# 2. System design

## 2.1 deployment diagram

<img width="1321" height="1031" alt="diagrama_despliegue drawio (1)" src="https://github.com/user-attachments/assets/184d9775-d85c-4f8a-88be-12914cb4ad20" />

The diagram shows the architecture and deployment of the **Dely Django Project**, an application developed in **Python/Django** that runs in a **Windows** environment.

The server contains the main dependencies (Django, Pillow, Matplotlib, Redis, Celery) and several internal applications:
- **promotions**: manages promotions and news.

- **properly**: handles restaurants and reviews.

- **account**: manages users, profiles, and points.

The database (SQLite3 or PostgreSQL) stores information about users, points, restaurants, and reviews.

Clients (PC or mobile) access the application via **HTTP**, and the server can interact with other external services such as **Gemini** and **Bootstrap**.

important: The News module was added to complement the promotions system within Appdely.

Its main function is to inform users about relevant updates, such as newly registered restaurants, featured dishes, or special events.

## 2.2. Component Diagram 
---

![diagramaDeComponentes_2](https://github.com/user-attachments/assets/63a36b44-cb8c-4ac6-9823-2c8462598ddd)

The component diagram shows the overall structure of the Appdely application, divided into three main modules:

Appdely: coordinates user interaction with promotions and the authentication system.

Account: manages registration, login, user profiles, and points.

Promotions: manages the promotions, news, and rewards available in the application.

The dependencies between these modules indicate how they communicate through well-defined interfaces (e.g., authentication, profile, and promotions).

important: The News module was added to complement the promotions system within Appdely.

Its main function is to inform users about relevant updates, such as newly registered restaurants, featured dishes, or special events.

## 2.3. Data Model

<img width="1209" height="621" alt="MySQL_demo_physical_data_model-2025-11-09_11-49" src="https://github.com/user-attachments/assets/1e78e139-2bfa-48e6-9cd8-989ba1bf36f5" />

The data model represents how information is organized within the Appdely database.

It includes entities such as users, promotions, news, and points, showing their relationships and foreign keys.

This diagram defines the structure that allows the three modules to share and query information consistently.

important: The News module was added to complement the promotions system within Appdely.

Its main function is to inform users about relevant updates, such as newly registered restaurants, featured dishes, or special events.

## 3. Usability analysis

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
|------------------------|------------------------------|---------------------------------------|
| The restaurant registration by email works, but the form doesn’t clearly indicate when a required field is missing. | Add real-time validation messages and visual indicators for incomplete fields. | Yes |
| The page loads quickly, but the location map takes a few seconds to display. | Optimize the map component loading (e.g., preloading scripts or using lazy loading). | No |
| The menu section is clear, but there’s no way to filter by food type or price. | Implement interactive filters (e.g., “fast food”, “drinks”, “desserts”). | Yes|
| New restaurant notifications appear correctly but are too subtle and easy to miss. | Make notifications more visible, with an animated icon or popup alert. | Yes |
| The restaurant visit analysis shows useful charts, but there’s no explanation for each metric. | Add labels or tooltips explaining “unique visits”, “menu clicks”, etc. | Yes |
