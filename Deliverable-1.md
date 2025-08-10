# 1. Introduction
## 1.1. Product perspective
**Dely** is a web application developed using Django. Its main goal is to help people decide where to eat by showing quality restaurant options and giving visibility to new local businesses. The platform works independently, but in the future it could be connected to external services like Google Maps or social media.

 **a) System interfaces**:
At this stage, the system doesn’t rely on external systems. However, it could integrate with external APIs (e.g., Google Maps or Instagram) to show maps or share reviews in the future.

**b) User interfaces**:
Users will interact with the system through a responsive website that works on both desktop and mobile devices. Key screens include:
- Sign up/login
- Restaurant listing
- User reviews
- Points system
- User profile

**c) Hardware interfaces**:
No special hardware is needed. The system will be accessible from any device with an internet connection and a modern web browser.

**d) Software interfaces**:
- **Backend:** Django  
- **Frontend:** Django templates with HTML, CSS, and some JavaScript  
- **Database:** Relational database compatible with Django  
- Future possibility: REST API for a mobile version

**e) Communications interfaces**:
The system will use the HTTP/HTTPS protocol for all communication between the frontend and backend.  
If APIs are used, they will follow the REST standard, and all sensitive information will be encrypted using HTTPS.

**f) Memory**:
The application will store:
- User data (accounts, points, activity history)
- Restaurant data (name, description, location, pictures)
- Reviews and ratings

All of this will be handled using a relational database.

**g) Operations**:
The system will be available **24/7** and deployed to a cloud platform.  
Basic maintenance tasks and data backups will be implemented.  
Admin users will have special permissions to manage restaurants and moderate reviews.

**h) Site adaptation requirements**:
The system should adapt to different cities or regions by showing localized content.  
Django's built-in internationalization features could be used in the future to support multiple languages.

---

## 1.2 Product Functions
The main functions of **Dely** are focused on helping users find quality places to eat and encouraging new restaurants to grow through visibility and customer reviews. The system is designed to be user-friendly and efficient.

**Key product functions:**:
- **User registration and login:** Users can create an account, log in, and manage their personal profile.
- **Restaurant browsing and filtering:** Explore restaurants by location, food type, or rating.
- **Detailed restaurant view:** Each restaurant has a profile page with description, location, photos, reviews, and discounts.
- **User reviews and ratings:** Logged-in users can leave comments and ratings.
- **Points and rewards system:** Earn points by reviewing restaurants and redeem them for discounts.
- **Restaurant registration and dashboard:** Business owners can manage their restaurant profile and view analytics.
- **Search and recommendation engine:** Suggest restaurants based on user’s location and preferences.
- **Responsive design:** Works on both mobile and desktop browsers.
- **Security features:** Secure data handling with Django’s authentication and HTTPS.

---

## 1.3 User Characteristics
The **Dely** application is designed for three main types of users:  
1. General users  
2. Restaurant owners  
3. System administrators

**General Users**:
- **Age:** Mostly teenagers and young adults
- **Education level:** High school or higher
- **Technical experience:** Basic browser use
- **Devices:** Mainly smartphones, but also desktop
- **Interests:** Discovering new places, writing reviews, earning discounts

**Restaurant Owners**:
- **Profile:** Adults managing food businesses
- **Technical knowledge:** Basic internet use
- **Motivation:** Gain visibility, attract customers, get feedback

**System Administrators**:
- **Profile:** Development team or maintenance staff
- **Technical level:** Advanced, able to manage content, moderate reviews, and solve issues

---

## 1.4 Limitations

**a) Regulatory policies**:
- Comply with **Habeas Data** (Colombia) or **GDPR** (Europe).
- Clear terms of service and privacy policy.

**b) Hardware limitations**:
- No specialized hardware required.
- Performance may vary on older devices.

**c) Interfaces to other applications**:
Future integrations may include:
- Google Maps for locations.
- Social media APIs (Instagram, Facebook).
- Online payment services.  
Integrations depend on third-party policies.

**d) Parallel operation**:
- Supports concurrent user sessions without performance loss.

**e) Audit functions (future versions)**:
- Log suspicious activity.
- Track profile changes.
- Analyze system usage for security and performance.

**f) Control functions**:
- Admins can remove offensive content, suspend/modify accounts, and change system settings.

**g) Signal handshake protocols**:
- Uses standard HTTP/HTTPS.
- APIs follow REST with standard response codes (`200 OK`, `401 Unauthorized`, `404 Not Found`).

**h) Quality requirements**:
- Page load: under 2 seconds.
- Availability: 99% monthly uptime.

**i) Criticality of the application**:
- Not a critical system but must:
  - Ensure data integrity and privacy.
  - Provide smooth user experience.
  - Manage points and rewards fairly.

**j) Safety and security considerations**:
- Protection against:
  - SQL Injection
  - XSS
  - CSRF
- Use HTTPS for all communication.
- Passwords encrypted with **bcrypt** or equivalent.

**k) Physical/mental considerations**:
- Accessibility features:
  - Proper color contrast.
  - Screen reader compatibility.
  - Keyboard navigation.
  - Minimal visual clutter or distracting animations.

# 3. Specific requirements
 
# 3.1 Functions

## 👤 User Management
| Requirement |
|-------------|
| The system shall provide the user with the ability to register by entering a unique username, an email address, and a password. |
| The system will validate the user's credentials during login and provide access to all available activities. Otherwise, it will only allow viewing of the page. |
| The system shall provide the user with the ability to edit their personal profile, including a profile picture, a bio, and contact preferences. |
| The system shall provide the user with the ability to recover their account via password reset functionality using the registered email. |
| The system shall provide the user with the ability to log out from any page where they are authenticated. |

---

## 🍽️ Restaurant Listings & Search
| Requirement |
|-------------|
| The system shall display a list of restaurants including name, cuisine type, average rating, and a thumbnail image. |
| The system shall provide the user with the ability to filter restaurants by location, food category, and rating. |
| The system shall provide the user with the ability to search for restaurants using a search bar with name-based autocomplete. |

---

## ⭐ Restaurant Details & Reviews
| Requirement |
|-------------|
| The system shall display a detailed restaurant profile including name, description, address, photos, reviews, and available promotions. |
| The system shall provide the user with the ability to submit a review including a rating between 1 and 5 stars and a comment. |
| The system shall provide the user with the ability to edit or delete their own reviews. |
| The system shall calculate and display the average rating of each restaurant based on submitted user reviews. |

---

## 🎁 Points & Rewards System
| Requirement |
|-------------|
| After a valid review submission, the system shall assign points to the user. |
| The system shall provide the user with the ability to view their current points and the history of point-earning actions. |
| The system shall provide the user with the ability to redeem their points for available discounts offered by participating restaurants. |

---

## 🏪 Restaurant Owner Features
| Requirement |
|-------------|
| The system shall provide business owners with the ability to register a restaurant by submitting business information and uploading images. |
| The system shall provide restaurant owners with the ability to edit their restaurant profile including menus, description, and contact information. |
| The system shall display analytics to restaurant owners including number of views, reviews, and rating trends. |

---

## 📍 Recommendations & Responsiveness
| Requirement |
|-------------|
| The system shall suggest restaurants to the user based on location and previous interactions. |
| The system shall display all pages correctly on mobile phones, tablets, and desktop browsers without losing access to any main features. |

---

# 3.2 Usability Requirements

| Requirement |
|-------------|
| The system shall allow a new user to complete the registration process within 2 minutes in 90% of the usability tests. |
| The system shall display restaurant search results within 3 seconds after entering a search term in at least 90% of cases. |
| The system shall be usable from mobile devices with all core functionalities available and no horizontal scrolling in standard resolutions. |
| The system shall provide intuitive navigation such that at least 85% of first-time users can locate the restaurant review section without external help. |
| The system shall provide visual feedback (loading indicators, confirmation messages) for user actions within 1 second in at least 95% of cases. |


