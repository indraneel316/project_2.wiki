Welcome to the project_2 wiki!


# Group 1

1. Tanu Priya - ki7085
2. Indraneel Parthasarathy - vo2786
3. Sri Vidya Rani Narala - oj1211


# App Purpose
NutriNinja serves as a personal cooking assistant, which enables users to seamlessly integrate their Facebook accounts for a personalized culinary experience. Upon signing up, users can access their Facebook photos and select food images to explore. The app also allows the use of public URLs from Facebook posts or manual uploads. The key features of our application are as follows:

* Photo Access and Selection: Users can select food photos from their Facebook account, enter a public URL, or upload directly.
* Food Recognition: Utilizes Google Vision API to identify and label food items in the selected images.
* Recipe Suggestions: Integrates with Spoonacular API to provide tailored recipe suggestions based on identified food items.
* Interactive Recipe Exploration: Users can view detailed recipes and step-by-step cooking instructions.


# Interface Mockup
Before exploring the website mockup, it's essential to grasp how our application's backend functions to better understand the user interaction with the site.

The following flowchart demonstrates how users interact with the app and how results are generated using Google Vision API and third-party  APIs like Spoonacular. 
![untitled](https://github.com/user-attachments/assets/9ae8bfe4-63d7-414a-9cb7-9de303b1899e)

## Tech Stack
### Frontend:
Developed using modern web technologies such as HTML, CSS, and JavaScript for an intuitive user interface.
### Backend:
Built with Node.js to handle server-side logic and API integrations.
### APIs Used:
* Facebook Graph API for user authentication and photo access.
* Google Vision API for image recognition and labeling.
* Spoonacular API for fetching recipe suggestions.


## Sign Up Page
The Sign Up page offers a simple and intuitive interface for new users. It features fields for entering a username, email, and password. Users can choose to sign up directly or use Facebook authentication by clicking the "Sign Up with Facebook" button. This integration streamlines the registration process by allowing quick access through existing Facebook credentials.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2f721234-cb95-4e70-8867-d81b00ef58b9">

## Sign In Page
The Sign In page is designed for returning users. It includes fields for email and password entry. Users can log in directly or opt for Facebook authentication by selecting the "Login with Facebook" button. This feature provides a seamless login experience, leveraging Facebook credentials for easy access to the app.
<img width="1000" alt="image (1)" src="https://github.com/user-attachments/assets/b5acc04a-f9a3-42a6-b419-6dbf0a7f5e83">

## Photos/Result Page
The Photos page serves as the final results display for NutriNinja.

### User Interaction Flow 
* Photo Selection: Choose a food photo from Facebook or upload one.
* Food Identification: The app displays the identified food item.
* Recipe Options: Users can click "Get Recipes" to view recipe suggestions.
* Detailed Instructions: Select a recipe to see full preparation steps.


### View Facebook Food Images

<img width="1000" alt="image1" src="https://github.com/user-attachments/assets/6baf5fb4-eb7b-4df7-875f-033c55aa75ba">



### Food Item Recognized by Google Vision API:

![image2](https://github.com/user-attachments/assets/b753430c-a0be-4fc4-be30-ed980c4fd059)



### Recipe Recommendations:
![image3](https://github.com/user-attachments/assets/e0cee0d0-c636-4f0e-a0d5-534de667c0b5)



### Detailed Step-by-Step Recipe Selected By The User:

![image4](https://github.com/user-attachments/assets/85dc35bb-611e-4917-acae-02bdb3f6fc99)







