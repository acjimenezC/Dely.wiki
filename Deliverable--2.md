# 1. Architecture & Data 
## 1.1 deployment diagram
<img width="3186" height="789" alt="diagrama diagrama" src="https://github.com/user-attachments/assets/bc667972-2dcf-4d16-b70e-55dff4f7800b" />

deploment diagram [diagramadespliguege.pdf](https://github.com/user-attachments/files/22213006/diagramadespliguege.pdf)

The deployment diagram shows how the **Dely** system is physically organized and how its components interact across devices, servers, and external services.

### 1.1.1 Client Devices
- **PC (Windows/MacOS)** with a web browser.  
- **Mobile devices (Android/iOS)** with a web browser.  
- Both connect to the application server through **HTTP**.

### 1.1.2. Application Server (Windows)
The application server runs on **Windows** and provides the execution environment for the Dely system.  

**Installed on the operating system:**
- Python (programming language)  
- pip (package manager)  
- git (version control system)  

**Installed from the project (requirements.txt):**
- Django (framework)  
- Pillow (image processing)  
- matplotlib (data visualization)  
- Redis (cache and queues)  
- Celery (asynchronous task management)  

### 1.1.3. Dely Django Project
The Django project **Dely** runs inside the server and contains the following apps:

- **account**  
  - Manages users and profiles.  
  - Includes the **points system** (PointTransaction, Redemption).  

- **appdely**  
  - Manages restaurants and reviews.  

- **promociones**  
  - Manages restaurant promotions.  

Each app contains **templates (HTML files)**, **views (functions)**, and **models (database entities)**.  

### 1.1.4. Database (SQLite3 / PostgreSQL)
The database stores the system information:  
- User/Profile + Points  
- Restaurant/Review  
- Promotion  

### 1.1.5. External Services
The application server also connects to external services via **HTTP**:
- **Bootstrap Server** → for CSS styles.  
- **Gemini Server** → for AI-based recommendations.  

---

### **Summary:**  
The deployment diagram of **Dely** illustrates how clients (PC and mobile) interact with the application server running on Windows, how the Django project is structured into apps (account, appdely, promociones), how data is stored in the database, and how external services (Bootstrap, Gemini) are integrated.
---

## 1.1 Implemention Diagram (opcional)

<img width="1281" height="1062" alt="image" src="https://github.com/user-attachments/assets/84a77bfb-ee5b-4899-915e-2ae8bf67b210" />

---

### 1.1.1 Implementation Description - Dely

| Module / File | Main Content | Description |
|---------------|--------------|-------------|
| **dely (main project)** | `manage.py`, `db.sqlite3`, `requirements.txt` | Core of the Django project. Contains the management file, the database, and main dependencies (`Django`, `Pillow`, `Matplotlib`, `Redis`, `Celery`). |
| **account** | `templates (login, signup, profile, points, redeem)`, `views.py`, `models.py` | Manages user accounts: registration, login, profile, points, and redemptions. Includes views (`signup`, `login`, `logout`, `profile_edit`, `points_dashboard`, `redeem`) and models (`Profile`, `PointTransaction`, `Redemption`). |
| **appdely** | `templates (business_list, business_detail, add_review)`, `views.py`, `models.py` | Handles businesses and reviews. Views allow listing businesses, viewing details, and adding reviews. Models include `Restaurant` and `Review`. |
| **promotions** | `templates (promos, promo_detail)`, `views.py`, `models.py` | Manages app promotions. Includes views (`promos_list`, `promo_detail`) and the `Promotion` model. |
| **static** | `CSS`, `JS` | Static files providing styling and dynamic behavior to the interface. |

---
## 1.2. Component Diagram 
---
<img width="741" height="551" alt="diagramaDeComponentes2 drawio" src="https://github.com/user-attachments/assets/aeaa439d-ce40-4027-a668-a50174253aa0" />

---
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

---

## 1.3. Data Model

<img width="1030" height="636" alt="MySQL_demo_physical_data_model-2025-09-05_16-54" src="https://github.com/user-attachments/assets/659aae0e-8692-4670-86af-73a93662ed6d" />

---
### 1.3.1 "Database Model - AppDely"

---

| Entity | Description | Main Attributes |
|--------|-------------|------------------|
| **account_user** | Represents registered users in the system. | `id` (PK), `username`, `email`, `password`, `date_joined` |
| **account_profile** | Additional user information (profile). | `id` (PK), `user_id` (FK to account_user), `avatar`, `bio` |
| **account_point_transaction** | Point transactions associated with a profile. | `id` (PK), `profile_id` (FK), `amount`, `created_at` |
| **account_redemption** | Records of rewards redeemed by a profile. | `id` (PK), `profile_id` (FK), `reward`, `created` |
| **promociones_promotion** | Promotions published on the platform. | `id` (PK), `title`, `description`, `image` |
| **appedly_restaurant** | Restaurants available in the application. | `id` (PK), `name`, `image`, `description` |
| **appedly_review** | Reviews written by users about restaurants. | `id` (PK), `text`, `rating`, `restaurant` (FK to appedly_restaurant), `user_id` (FK to account_user), `created_at` |
---

### 1.3.2 Relationships (Summary)

- **account_user → account_profile**  
  A user can have one profile (**one-to-one**).

- **account_profile → account_point_transaction**  
  A profile can have multiple point transactions (**one-to-many**).

- **account_profile → account_redemption**  
  A profile can perform multiple reward redemptions (**one-to-many**).

- **account_user → appedly_review**  
  A user can write multiple reviews (**one-to-many**).

- **appedly_restaurant → appedly_review**  
  A restaurant can receive multiple reviews (**one-to-many**).

- **promociones_promotion**  
  This table is independent (no relationships with other tables).


# 2. Mockups
<img width="484" height="540" alt="image" src="https://github.com/user-attachments/assets/13641a90-3726-4a0c-94da-c710466fd302" />


<img width="708" height="474" alt="image" src="https://github.com/user-attachments/assets/f25080e7-ec4f-4643-99cb-15dc2c0c7df2" />

<img width="699" height="556" alt="image" src="https://github.com/user-attachments/assets/59719b0a-e91f-4663-be70-53bb158907ee" />

# 3. Repository 

[requirements.txt](https://github.com/user-attachments/files/22191952/requirements.txt)

[README.txt](https://github.com/user-attachments/files/22191966/README.txt)

![Imagen de WhatsApp 2025-09-06 a las 17 13 03_63f3f719](https://github.com/user-attachments/assets/d99264f1-eab7-4183-a6c5-f52388daa747)

<img width="1461" height="251" alt="image" src="https://github.com/user-attachments/assets/16f37321-8208-49d2-ad64-c40f74cd3fa8" />


# 4. Video

https://youtu.be/If7iclobFKU
