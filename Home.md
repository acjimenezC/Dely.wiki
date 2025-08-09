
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