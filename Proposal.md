Welcome to the project_2 wiki!


# Group 1

1. Tanu Priya - ki7085
2. Indraneel Parthasarathy - vo2786
3. Sri Vidya Rani Narala - oj1211


# App Purpose
NutriNinja serves as a personal nutrition assistant, dedicated to providing accessible and informed food choices for everyone. The app empowers users with the knowledge needed for healthier living by simplifying complex nutritional information into actionable insights. With real-time analysis, our application helps users understand meal content, plan diets, and achieve health goals more easily.

With NutriNinja, you can create a personal account to maintain and track your dietary history. Our app uses Facebook authentication for easy sign-in and can scan your Facebook photos to provide nutritional values if you choose. By leveraging AI technology, NutriNinja recognizes food items from your photos and provides detailed nutritional information including calories, macronutrients, vitamins, and minerals instantly. With a user-friendly interface and access to a comprehensive food database, NutriNinja is perfect for anyone looking to enhance their diet and well-being.


# Interface Mockup
Before exploring the website mockup, it's essential to grasp how our application's backend functions to better understand the user interaction with the site.

The following flowchart demonstrates how users interact with the app and how results are generated using Google Vision API and third-party nutrition databases' APIs. 
![Flow - Page 2](https://github.com/user-attachments/assets/bd7ce629-ad62-471c-b8df-54b4095fa6c9)



## Home Page
The home page includes a navigation menu with links to Home, About, Product, Contact, Users, and Sign In options. The main headline, "Discover Nutrition with Precision", highlights the app's capabilities, and a "Learn More" button encourages further exploration.
<img width="1000" alt="Screenshot 2024-10-21 at 9 15 35 PM" src="https://github.com/user-attachments/assets/38f2aabd-6d7d-459e-9444-9505c2fc9ff8">



## Sign Up Page
The Sign Up page offers a simple and intuitive interface for new users. It features fields for entering a username, email, and password. Users can choose to sign up directly or use Facebook authentication by clicking the "Sign Up with Facebook" button. This integration streamlines the registration process by allowing quick access through existing Facebook credentials.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2f721234-cb95-4e70-8867-d81b00ef58b9">

## Sign In Page
The Sign In page is designed for returning users. It includes fields for email and password entry. Users can log in directly or opt for Facebook authentication by selecting the "Login with Facebook" button. This feature provides a seamless login experience, leveraging Facebook credentials for easy access to the app.
<img width="1000" alt="image (1)" src="https://github.com/user-attachments/assets/b5acc04a-f9a3-42a6-b419-6dbf0a7f5e83">

## Product/Result Page
The Products page serves as the final results display for NutriNinja. It showcases analyzed food items with visually appealing cards. Each card includes key metrics such as calories, fats, carbohydrates, and proteins.

* The user uploads food photos to Facebook.
* The component fetches those photos via Facebook's Graph API.
* Google Vision API analyzes the food photos to detect food items and their nutritional content.
* The nutritional data, including potential allergens, is displayed to the user.
* Users can input additional custom ingredients manually if the Vision API misses any.
* Both Vision API-detected and user-inputted nutritional data are displayed, allowing for calorie and nutrient tracking.
* User Can keep track of the nutrition information of the food of his/her photos in the profile.

<img width="1000" alt="Screenshot 2024-10-22 at 1 08 25 AM" src="https://github.com/user-attachments/assets/c3237838-a341-4dd6-8832-d13503735e65">

### # View Facebook Food Images

![image](https://github.com/user-attachments/assets/28837b11-d40f-4bcc-8ec6-4a156e7eb346)

### Custom Ingredients Input:

![image](https://github.com/user-attachments/assets/2f176b92-b0b9-4d13-837c-ebb72746eb53)

### Calorie Tracking:

![image](https://github.com/user-attachments/assets/596ecec5-2152-493e-8a3d-6ecebeaa9e1b)

### Allergen Detection & Social Sharing::

![image](https://github.com/user-attachments/assets/7977abae-e72c-4975-8049-9a52bf0f5e4d)

### Dietary Recommendations

![image](https://github.com/user-attachments/assets/0b17ba91-d42e-42f7-982f-48bc8b4deac1)




