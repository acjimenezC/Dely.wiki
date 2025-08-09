
![imagenDely](https://github.com/user-attachments/assets/9215f5df-a13d-4aef-813a-e4fe0a791b4b)
# Welcome to the Deli wiki!

Dely is a web app that helps users find restaurants based on their preferences. It offers personalized recommendations and highlights new or lesser-known places, making it easier to decide where to eat. It also helps restaurants gain visibility through user reviews.


Have you ever been hungry but had no idea where to eat? You spend minutes scrolling through social media, get overwhelmed by too many options, and end up going to the same place as always.

That’s why we created Dely, a website that does the work for you. Just choose your preferences, and Dely shows you the best options nearby, with clear menus and real reviews. Discovering new restaurants has never been easier!

And the best part: you earn points for leaving reviews and redeem them for discounts, while restaurants gain more visibility and customers. Everyone wins. Dely: let your next meal find you.

# Objective
The main objective of the Dely platform is to provide an intuitive, fast, and reliable web application that connects users with restaurants, allowing them to discover, review, and rate dining options. The system aims to enhance the customer experience by offering personalized recommendations, a transparent review system, and a points-based rewards program that benefits both users and restaurant owners.

Specifically, the platform seeks to:

Facilitate user interaction by enabling account creation, profile management, and secure authentication.

Improve restaurant visibility through detailed profiles, menus, promotions, and analytics for business owners.

Provide efficient search and filtering so users can quickly find restaurants by location, cuisine type, or rating.

Promote engagement with a review and rating system that rewards users through a points redemption mechanism.

Ensure accessibility and responsiveness across mobile devices, tablets, and desktop browsers.

By achieving these goals, Dely positions itself as a bridge between food lovers and restaurant businesses, fostering trust, transparency, and mutual growth in the dining industry.
# 1. Introduction
## 1.1. Product perspective
**Dely** is a web application developed using Django. Its main goal is to help people decide where to eat by showing quality restaurant options and giving visibility to new local businesses. The platform works independently, but in the future it could be connected to external services like Google Maps or social media.

### a) System interfaces
At this stage, the system doesn’t rely on external systems. However, it could integrate with external APIs (e.g., Google Maps or Instagram) to show maps or share reviews in the future.

### b) User interfaces
Users will interact with the system through a responsive website that works on both desktop and mobile devices. Key screens include:
- Sign up/login
- Restaurant listing
- User reviews
- Points system
- User profile

### c) Hardware interfaces
No special hardware is needed. The system will be accessible from any device with an internet connection and a modern web browser.

### d) Software interfaces
- **Backend:** Django  
- **Frontend:** Django templates with HTML, CSS, and some JavaScript  
- **Database:** Relational database compatible with Django  
- Future possibility: REST API for a mobile version

### e) Communications interfaces
The system will use the HTTP/HTTPS protocol for all communication between the frontend and backend.  
If APIs are used, they will follow the REST standard, and all sensitive information will be encrypted using HTTPS.

### f) Memory
The application will store:
- User data (accounts, points, activity history)
- Restaurant data (name, description, location, pictures)
- Reviews and ratings

All of this will be handled using a relational database.

### g) Operations
The system will be available **24/7** and deployed to a cloud platform.  
Basic maintenance tasks and data backups will be implemented.  
Admin users will have special permissions to manage restaurants and moderate reviews.

### h) Site adaptation requirements
The system should adapt to different cities or regions by showing localized content.  
Django's built-in internationalization features could be used in the future to support multiple languages.

---

## 1.2 Product Functions
The main functions of **Dely** are focused on helping users find quality places to eat and encouraging new restaurants to grow through visibility and customer reviews. The system is designed to be user-friendly and efficient.

### Key product functions:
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

### General Users
- **Age:** Mostly teenagers and young adults
- **Education level:** High school or higher
- **Technical experience:** Basic browser use
- **Devices:** Mainly smartphones, but also desktop
- **Interests:** Discovering new places, writing reviews, earning discounts

### Restaurant Owners
- **Profile:** Adults managing food businesses
- **Technical knowledge:** Basic internet use
- **Motivation:** Gain visibility, attract customers, get feedback

### System Administrators
- **Profile:** Development team or maintenance staff
- **Technical level:** Advanced, able to manage content, moderate reviews, and solve issues

---

## 1.4 Limitations

### a) Regulatory policies
- Comply with **Habeas Data** (Colombia) or **GDPR** (Europe).
- Clear terms of service and privacy policy.

### b) Hardware limitations
- No specialized hardware required.
- Performance may vary on older devices.

### c) Interfaces to other applications
Future integrations may include:
- Google Maps for locations.
- Social media APIs (Instagram, Facebook).
- Online payment services.  
Integrations depend on third-party policies.

### d) Parallel operation
- Supports concurrent user sessions without performance loss.

### e) Audit functions (future versions)
- Log suspicious activity.
- Track profile changes.
- Analyze system usage for security and performance.

### f) Control functions
- Admins can remove offensive content, suspend/modify accounts, and change system settings.

### g) Signal handshake protocols
- Uses standard HTTP/HTTPS.
- APIs follow REST with standard response codes (`200 OK`, `401 Unauthorized`, `404 Not Found`).

### h) Quality requirements
- Page load: under 2 seconds.
- Availability: 99% monthly uptime.

### i) Criticality of the application
- Not a critical system but must:
  - Ensure data integrity and privacy.
  - Provide smooth user experience.
  - Manage points and rewards fairly.

### j) Safety and security considerations
- Protection against:
  - SQL Injection
  - XSS
  - CSRF
- Use HTTPS for all communication.
- Passwords encrypted with **bcrypt** or equivalent.

### k) Physical/mental considerations
- Accessibility features:
  - Proper color contrast.
  - Screen reader compatibility.
  - Keyboard navigation.
  - Minimal visual clutter or distracting animations.

# 3. Specific requirements 

## 3.1 Functions
### Functional Requirements

1. The system shall provide the user with the ability to register by entering a unique username, an email address, and a password.

2. The system shall validate the user's credentials during login and provide access to all available activities; otherwise, it will only allow viewing of the page.

3. The system shall provide the user with the ability to recover their account via password reset functionality using the registered email.

4. The system shall display a list of restaurants including name, cuisine type, average rating, and a thumbnail image.

5. The system shall provide the user with the ability to filter restaurants by location, food category, and rating.

6. The system shall display a detailed restaurant profile including name, description, address, photos, reviews, and available promotions.

7. The system shall provide the user with the ability to submit a review including a rating between 1 and 5 stars and a comment.

8. The system shall calculate and display the average rating of each restaurant based on submitted user reviews.

9. The system shall provide the user with the ability to redeem their points for available discounts offered by participating restaurants.

10. The system shall display all pages correctly on mobile phones, tablets, and desktop browsers without losing access to any main features.

### Non-Functional Requirements

1. The system shall allow a new user to complete the registration process within 2 minutes in 90% of usability tests.

2. The system shall display restaurant search results to the user within 3 seconds after entering a search term in at least 90% of cases.

3. The system shall be usable from mobile devices with all core functionalities available and no horizontal scrolling in standard resolutions.

4. The system shall provide intuitive navigation such that at least 85% of first-time users can locate the restaurant review section without external help.

5. The system shall provide visual feedback (e.g., loading indicators, confirmation messages) for user actions within 1 second in at least 95% of cases.

6. All reviews must be linked to valid users and restaurants; primary and foreign keys shall be enforced.

7. Ratings must strictly be within the 1–5 range.

8. User, review, and points data must be retained even if the user stops using the platform, for statistical and historical consistency.

9. If a user account is deleted, their reviews will not be erased but instead marked as "anonymous" or inactive.

10. System usage logs (such as points history or activity) must be stored for at least 2 years for audit and analysis purposes.