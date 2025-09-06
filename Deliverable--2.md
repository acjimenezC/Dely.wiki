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

### 1.3.1 "Database Model - AppDely"


# 📌 Entities and Attributes (in English)

<details>
<summary>📂 account_user</summary>

Represents registered users in the system.  
**Main Attributes:**  
- `id` (PK)  
- `username`  
- `email`  
- `password`  
- `date_joined`  

</details>

<details>
<summary>📂 account_profile</summary>

Additional user information (profile).  
**Main Attributes:**  
- `id` (PK)  
- `user_id` (FK to account_user)  
- `avatar`  
- `bio`  

</details>

<details>
<summary>📂 account_point_transaction</summary>

Point transactions associated with a profile.  
**Main Attributes:**  
- `id` (PK)  
- `profile_id` (FK)  
- `amount`  
- `created_at`  

</details>

<details>
<summary>📂 account_redemption</summary>

Records of rewards redeemed by a profile.  
**Main Attributes:**  
- `id` (PK)  
- `profile_id` (FK)  
- `reward`  
- `created`  

</details>

<details>
<summary>📂 promociones_promotion</summary>

Promotions published on the platform.  
**Main Attributes:**  
- `id` (PK)  
- `title`  
- `description`  
- `image`  

</details>

<details>
<summary>📂 appedly_restaurant</summary>

Restaurants available in the application.  
**Main Attributes:**  
- `id` (PK)  
- `name`  
- `image`  
- `description`  

</details>

<details>
<summary>📂 appedly_review</summary>

Reviews written by users about restaurants.  
**Main Attributes:**  
- `id` (PK)  
- `text`  
- `rating`  
- `restaurant` (FK to appedly_restaurant)  
- `user_id` (FK to account_user)  
- `created_at`  

</details>

---

# 🔗 Relationships (Summary)

<details>
<summary>account_user → account_profile</summary>
A user can have one profile (**one-to-one**).
</details>

<details>
<summary>account_profile → account_point_transaction</summary>
A profile can have multiple point transactions (**one-to-many**).
</details>

<details>
<summary>account_profile → account_redemption</summary>
A profile can perform multiple reward redemptions (**one-to-many**).
</details>

<details>
<summary>account_user → appedly_review</summary>
A user can write multiple reviews (**one-to-many**).
</details>

<details>
<summary>appedly_restaurant → appedly_review</summary>
A restaurant can receive multiple reviews (**one-to-many**).
</details>

<details>
<summary>promociones_promotion</summary>
This table is independent (no relationships with other tables).
</details>




