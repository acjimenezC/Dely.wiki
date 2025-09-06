# 1. Architecture & Data 
## 1.1. Deployment Diagram

<img width="1281" height="1062" alt="image" src="https://github.com/user-attachments/assets/84a77bfb-ee5b-4899-915e-2ae8bf67b210" />

### 1.1.1 Implementation Description - Dely

| Module / File | Main Content | Description |
|---------------|--------------|-------------|
| **dely (main project)** | `manage.py`, `db.sqlite3`, `requirements.txt` | Core of the Django project. Contains the management file, the database, and main dependencies (`Django`, `Pillow`, `Matplotlib`, `Redis`, `Celery`). |
| **account** | `templates (login, signup, profile, points, redeem)`, `views.py`, `models.py` | Manages user accounts: registration, login, profile, points, and redemptions. Includes views (`signup`, `login`, `logout`, `profile_edit`, `points_dashboard`, `redeem`) and models (`Profile`, `PointTransaction`, `Redemption`). |
| **appdely** | `templates (business_list, business_detail, add_review)`, `views.py`, `models.py` | Handles businesses and reviews. Views allow listing businesses, viewing details, and adding reviews. Models include `Restaurant` and `Review`. |
| **promotions** | `templates (promos, promo_detail)`, `views.py`, `models.py` | Manages app promotions. Includes views (`promos_list`, `promo_detail`) and the `Promotion` model. |
| **static** | `CSS`, `JS` | Static files providing styling and dynamic behavior to the interface. |

[diagrama_Implementacion_2.pdf](https://github.com/user-attachments/files/22181093/diagrama_Implementacion_2.pdf) 

## 1.2. Component Diagram 

<img width="741" height="551" alt="diagramaDeComponentes2 drawio" src="https://github.com/user-attachments/assets/aeaa439d-ce40-4027-a668-a50174253aa0" />

### 1.2.1 Component Description - Dely

| Component | Main Interfaces | Description |
|-----------|-----------------|-------------|
| **AppDely** | `business_list`, `add_review`, `business_detail` | Core of the application. Allows viewing businesses, accessing details, and adding reviews. |
| **Promotions** | `promos_list`, `promo_detail` | Manages and displays available promotions with their details. |
| **Account** | `login`, `signup`, `profile`, `logout`, `redeem` | Handles authentication, signup, user profile, logout, and point redemption. |
| **Reviews** | `add_review` | Allows authenticated users to leave reviews on businesses. |
| **Businesses** | `business_list`, `business_detail` | List and details of businesses registered in the app. |
| **Points Dashboard** | `points_dashboard` | Displays accumulated and redeemable user points. |
| **Redeem Points** | `redeem` | Function that allows converting points into rewards. |



## 1.3. Data Model

<img width="1030" height="636" alt="MySQL_demo_physical_data_model-2025-09-05_16-54" src="https://github.com/user-attachments/assets/659aae0e-8692-4670-86af-73a93662ed6d" />




