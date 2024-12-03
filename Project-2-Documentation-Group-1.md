---

# NutriNinja

## 1. Introduction

- **Application Name**: NutriNinja
- **Deployed Application URL**: [NutriNinja](https://frontend1-dot-nutrininja-443507.uw.r.appspot.com/)
- **Team Members:**
  - Tanu Priya - ki7085
  - Indraneel Parthasarathy - vo2786
  - Sri Vidya Rani Narala - oj1211

### **Test Credentials and Login Guide**

#### **Test Credentials**
The following credentials are provided for testing purposes:

- **Email**: `nvidya121@gmail.com`
- **Password**: `Snowflake@1`

#### **Login Guide**
1. **Log in to [Facebook](https://www.facebook.com/)**:
   - Open a new tab in your browser.
   - Navigate to [Facebook](https://www.facebook.com).
   - Click on the **Login** button.
   - Enter the provided test credentials and log in.

2. **Access the Website**:
   - After successfully logging into Facebook, open a new tab and navigate to our website - [NutriNinja](https://frontend1-dot-nutrininja-443507.uw.r.appspot.com/)

3. **Use "Login with Facebook"**:
   - On the website, locate 'Sign in' and click the **Login with Facebook** button.
   - Follow the authentication prompts. If required, grant the necessary permissions.

4. **Begin Testing**:
   - Once authenticated, you will be redirected to the website's home page. You can now proceed with the testing process by navigating to our Dashboard.

> **Important**: Ensure that you are logged out of your personal Facebook account before using the test credentials.
---

## 2. Description

### NutriNinja: Your Personal Cooking Assistant

#### Introduction

Welcome to **NutriNinja**, your one-stop solution for a personalized culinary experience! With NutriNinja, you can:

- Seamlessly integrate your Facebook account to access food photos.
- Explore recipes using facebook photos or manual uploads.
- Redefine your cooking journey, one dish at a time!

#### Key Features

1. **Photo Access and Selection**: Select food photos from your Facebook account or upload images directly.

2. **Food Recognition**: Utilizes Google Vision API to identify and label food items in your photos.

3. **Recipe Suggestions**: Powered by OpenAI API to provide personalized recipe recommendations based on identified food items.

4. **Interactive Recipe Exploration**: View detailed recipes with step-by-step instructions for a superior cooking experience.

#### Why NutriNinja?

NutriNinja combines cutting-edge technology with a user-friendly design to enhance the joy of cooking for everyone. Whether you are a seasoned chef or a beginner, our app simplifies exploring, preparing, and enjoying meals.

#### Join Our Culinary Revolution

Join thousands of users creating delicious meals and making informed cooking decisions every day. With NutriNinja, embark on a smarter, more personalized culinary journey.

[Explore Recipes](https://frontend1-dot-nutrininja-443507.uw.r.appspot.com/)

---

## 3. Commit History and Issue Board Evolution

### Commit History Screenshots

- **Initial code setup with base functionalities**:
  ![Commit Screenshot 1](https://github.com/user-attachments/assets/37a16a33-a29f-416f-81c7-f256536c3cb9)

- **Added photo analysis feature using Google Vision API**:
  ![Commit Screenshot 2](https://github.com/user-attachments/assets/2c5fc89f-d78b-4fd4-a50f-bc9bc00af3ff)

- **Final touches and deployment scripts**:
  ![Commit Screenshot 3](https://github.com/user-attachments/assets/beaa1afd-f3c6-47ee-8b37-4b0063d5c62b)

### Issue Board Screenshots

- **Addressed user login issues and improved UX**:
  ![Issue Board 1](https://github.com/user-attachments/assets/9f5aea02-c1f9-493a-ad6a-104a0644e39b)

- **Resolved image upload bugs and optimized recipe suggestions**:
  ![Issue Board 2](https://github.com/user-attachments/assets/18f83954-d34a-4260-8217-be5fb608f672)

- **Image Hash Problem**:
  ![Issue Board 3](https://github.com/user-attachments/assets/2317c5a7-32fb-46a0-9f59-db240b4d44a3)

- **Delete Functionality Feature For Custom Upload**:
  ![Issue Board 4](https://github.com/user-attachments/assets/990a541f-cb59-4ad9-ab27-7d0323848d36)

- **All Issues Closed**:
  ![Issue Board 5](https://github.com/user-attachments/assets/b0015f11-ab8f-4e81-b800-b3a6e33ce05c)



---

## 4. Major Code Files

### Frontend Components

 - [userPhotos.jsx](https://github.com/indraneel316/project_2_group_1/blob/m2/frontend/src/pages/UserPhotos.jsx)
 - [tabContent.js](https://github.com/indraneel316/project_2_group_1/blob/m2/frontend/src/pages/TabContent.js)

#### *UserPhotos Component*
- *Purpose*: Manages the user experience for reviewing food photos, including uploading, analyzing, and managing photos.
- *Features*:
  - Displays photos in a grid format using PhotoCard components.
  - Fetches user-specific photos and saved analysis data from the backend.
  - Allows uploading new photos via CustomUpload.
  - Provides options to analyze selected photos, save results, and suggest recipes based on identified ingredients.
  - Includes modals for viewing photo details, managing ingredients, viewing recipe suggestions, and confirming photo removal.
  - Handles and displays error messages to the user.

#### *TabContent Component*
- *Purpose*: Displays the content for the active tab in the photo details modal.
- *Features*:
  - Supports three main tabs:
    - *Photo*: Displays the selected photo and enables photo analysis.
    - *Analysis*: Manages detected ingredients, custom ingredient addition, and dietary preferences.
    - *Recipe Suggestions*: Displays recipes generated based on ingredients and allows users to save analyzed data.
  - Includes an interactive interface for managing ingredients and dietary preferences.
  - Provides functionality to fetch and display recipe suggestions based on photo data.

---

### *Backend Components*

  - [filterFoodPhotos.js](https://github.com/indraneel316/project_2_group_1/blob/m2/backend/middleware/filterFoodPhotos.js)
  - [users.js](https://github.com/indraneel316/project_2_group_1/blob/m2/backend/routes/users.js)

#### *Express Router*
- *Purpose*: Provides API endpoints for managing user profiles, photos, and photo analysis data.
- *Endpoints*:
  - *PUT /profile*:
    - Updates user profile details such as name, email, and profile picture.
    - Stores updated information in Firestore.
  - *GET /photos*:
    - Fetches photos associated with a user based on their email.
  - *PUT /add-photo/:email*:
    - Validates whether a photo is food-related using the Google Vision API.
    - Uploads validated photos to an S3 bucket and associates them with the user's profile.
  - *POST /save-results*:
    - Saves or updates photo analysis data in Firestore.
  - *GET /retrieve-results*:
    - Retrieves saved photo analysis data for a user.
  - *DELETE /remove-photo*:
    - Removes a specific photo from a user's profile and updates Firestore records.

#### *Photo Processing Utilities*
- *Google Vision Integration*:
  - Utilizes the Vision API's labelDetection feature to identify food-related images.
  - Matches image labels with predefined food-related keywords to classify the content.
- *S3 Upload and Retrieval*:
  - Ensures photos are uniquely stored in an S3 bucket using SHA-256 hashes of image content.
  - Verifies if a photo already exists in S3 before uploading.
- *Helper Functions*:
  - *filterFoodPhotos*: Processes photo inputs and ensures only food-related images are stored in S3.
  - *downloadImage*: Downloads image content from a URL.
  - *convertImageToBase64*: Converts images to Base64 encoding for processing.

---

### *System Overview*
This system integrates a user-friendly frontend with a robust backend for managing food photos. The frontend provides an interactive interface for users to upload, analyze, and manage photos, while the backend handles data validation, storage, and retrieval efficiently. The Google Vision API and firestore storage enhance photo classification and secure storage, ensuring a seamless experience for users.

---

## 5. Demonstration of Application Working

### Application Interface and Features

**Home Page**: The landing page of the NutriNinja application, offering entry points to explore recipes.
  ![Home Page](https://github.com/user-attachments/assets/62f67a1b-ce26-48f4-aaec-a32d8d7f7086)

**About Page**: An explanation of NutriNinja's functionalities and core offerings.
  ![About Page](https://github.com/user-attachments/assets/872dcb89-a279-4431-9f25-9c0891964746)

**Contact Us**: A form for users to inquire and interact with the developers.
  ![Contact Us Page](https://github.com/user-attachments/assets/97edf5ea-01cb-4bc4-a470-174770bc6eab)

**Sign-in Form**: User login screen for returning users.
  ![Sign-in Form](https://github.com/user-attachments/assets/566bf1b9-1be5-435b-9b04-c01344875709)

**Sign-up Form**: User registration form for new users.
  ![Sign-up Form](https://github.com/user-attachments/assets/96bc714b-7f1c-450c-8901-c03a4a6de2e1)

**User Dashboard with Sign-Out**: The interface allowing users to sign out after logging in.
  ![User Dashboard with Sign-Out](https://github.com/user-attachments/assets/5e09ca05-46dd-4d4b-8f45-ed6422e2b7cf)

**Dashboard**: Primary component where users upload images for recipe analysis.
  ![User Dashboard](https://github.com/user-attachments/assets/698505e8-8755-4c4f-96bd-edc0cb0dde2c)

**Photo Upload**: Interface showing photo upload options and change functionality.
  ![Photo Upload](https://github.com/user-attachments/assets/0775c8c9-e35c-4e15-aeb1-b50d75a4e969)

**Photo Analysis**: Carousel for analyzing photos and viewing results.
  ![Photo Analysis](https://github.com/user-attachments/assets/80071f64-3252-4bd2-80d8-ee6bddfd2d25)

**Loading Spinner**: Displays a loader while waiting for analysis response.
  ![Loading Spinner](https://github.com/user-attachments/assets/25fb5ef1-d93e-4afd-8341-7d6103cf5ca1)

**Analyzed Ingredients**: Lists ingredients identified in photos with user options to add more.
  ![Analyzed Ingredients](https://github.com/user-attachments/assets/0706c09e-3050-4839-9171-777b05e347eb)

**User Preferences**: Interface for setting user diet, cuisine, and allergen information.
  ![User Preferences](https://github.com/user-attachments/assets/66b8b89e-7743-4d77-be22-72fa3b8ab26d)

**Recipe Suggestions**: Shows recipes generated based on image analysis and user choices.
  ![Recipe Suggestions](https://github.com/user-attachments/assets/047b258a-991e-4f84-b4f4-db8ede94b6f6)

**Save Recipe**: Option to save generated recipe results for future reference.
  ![Save Recipe](https://github.com/user-attachments/assets/b6e49cdc-3f40-4ce4-b150-a8650d2f0def)

**Image Deletion**: Functionality to remove unwanted photo uploads.
  ![Image Deletion](https://github.com/user-attachments/assets/24ebbfcb-244b-42ee-a74c-f0024acf66c2)

**Network Calls**: Backend activity showcasing request and response cycles.
  ![Network Call 1](https://github.com/user-attachments/assets/0585eebe-873f-44b3-bed6-79affe8e967c)

---

## 6. Facebook Integration

**Facebook**: State prior to adding images to Facebook.
![Before Facebook Post](https://github.com/user-attachments/assets/7240d7d9-3124-43a7-a367-ef6614a59d6c)

**Facebook Post**: Adding images to Facebook.
![After Facebook Post](https://github.com/user-attachments/assets/0236f0d4-692e-4dc5-98ae-faa1298a08ce)

**Facebook Fetch**: Fetching newly posted image data.
  ![After Facebook Fetch](https://github.com/user-attachments/assets/b6f796fe-c332-4515-9a8c-3202d45aad56)

**Two User Authentication Interaction**
* User 1
  - ![image](https://github.com/user-attachments/assets/e199646d-0ea0-4a53-8b9c-e8bbb727ab4d)
  - ![image](https://github.com/user-attachments/assets/466833c9-d20e-4d11-ae9e-de19f68aca3c)

* User 2
  - ![image](https://github.com/user-attachments/assets/cc8312eb-0061-4ec2-ac2c-6c3585f57445)
  - ![image](https://github.com/user-attachments/assets/a066c9c5-12a0-453b-8629-525cd8570c35)





---

## 7. Google Database

### Part 1: Setup and Structure

**Why Firestore for a Recipe-Generating App**

Firestore is ideal for our app because it provides real-time sync, NoSQL flexibility, supports Google Vision API, ensures scalability, and provides secure integration with Firebase Auth.

**Structure of Stored Data**

**Firestore Structure 1**: Organized view illustrating Firestore's NoSQL capabilities.
  ![Firestore Structure 1](https://github.com/user-attachments/assets/13fabb38-1992-4220-89e6-f021fefd7c3d)

**Firestore Structure 2**: Detailed hierarchy for easy access and modifications.
  ![Firestore Structure 2](https://github.com/user-attachments/assets/cf9560cc-1ccd-4d1d-baf5-65fa82b01c30)

**Firestore Structure 3**: Shows integrations for user-specific data and interactions.
  ![Firestore Structure 3](https://github.com/user-attachments/assets/3c269e25-e8b4-48a2-bb96-7617922ab011)

**Firestore Structure 4**: Demonstrates comprehensive user data association.
  ![Firestore Structure 4](https://github.com/user-attachments/assets/af499578-cfbe-4d7e-99cb-899b190798a7)

**Firestore Structure 5**: Enhances data organization for streamlined processing.
  ![Firestore Structure 5](https://github.com/user-attachments/assets/67ea9ef4-7913-4f51-821f-5e0f78e0cef8)

### Part 2: Data Operations

#### Data Addition

Before and after adding new image data:

**Before Image Addition**: Initial state without recent image data.
  ![Before Image Addition](https://github.com/user-attachments/assets/daa4c45b-a11e-4598-be28-9680a114355a)

**Before Database Update**: Firestore's state before new entries.
  ![Firestore Before Upload](https://github.com/user-attachments/assets/ccab52c3-bc96-4b90-992e-e786674319f6)

**After Image Addition**: Updated UI showcasing newly added photos.
  ![After Image Addition](https://github.com/user-attachments/assets/6f7558a1-16d8-4a03-964e-925f39edd09c)

**After Database Update**: Refreshed data reflecting recent additions.
  ![Firestore After Upload](https://github.com/user-attachments/assets/5359871d-2ead-4215-9eee-763474c0baa4)

#### Data Updation

Before and after conducting analysis on images:

**Before Analysis**: Snapshot prior to executing image analysis.
  ![Before Analysis](https://github.com/user-attachments/assets/c08a8be7-b843-4856-a6c4-373abdde48dc)

**Before Firestore Update**: Initial Firestore state awaiting changes.
  ![Firestore Before Analysis](https://github.com/user-attachments/assets/c5aeb941-cf79-44ce-b760-29a836a2fb86)

**After Analysis**: UI reflecting updates from analysis results.
  ![After Analysis](https://github.com/user-attachments/assets/976ae296-2b29-4581-a55c-8cc9a6f9c04a)

**After Firestore Update**: Database showing integrated analysis outcomes.
  ![Firestore After Analysis](https://github.com/user-attachments/assets/e510e5b9-88e9-44f6-901f-ba9b3a47f4f1)

**New Firestore Data**: Enhanced database with recent data entries.
  ![New Firestore Data](https://github.com/user-attachments/assets/de7cf887-439d-43de-b78f-6ec36305f173)

#### Data Deletion

Before and after data removal processes:

**Before Data Deletion**: Shows existing state before any deletions.
  ![Before Data Deletion](https://github.com/user-attachments/assets/6f7558a1-16d8-4a03-964e-925f39edd09c)

**Before Firestore Modification**: Awaiting database for next operation.
  ![Firestore Before Deletion](https://github.com/user-attachments/assets/5359871d-2ead-4215-9eee-763474c0baa4)

**After Data Deletion**: Demonstrates the UI post data removal actions.
  ![After Data Deletion](https://github.com/user-attachments/assets/5651f0b4-e91f-4ea1-9273-ecc267e03f3f)

**After Firestore Modification**: Reflects updated database sans removed items.
  ![Firestore After Deletion](https://github.com/user-attachments/assets/87e953b5-eda1-475b-bba9-f4bb62c5647e)

---

## 8. Code Styling, Comments, and Structure

### Reference Code Screenshots

**Styled Code 1**: Illustrates styling consistency and appropriate in-line comments.
  ![Styled Code 1](https://github.com/user-attachments/assets/3f7b3916-252c-49f4-a464-8dbc9ddbe96a)

**Styled Code 2**: Sample Code to demonstrates code coherence and structure clarity.
  ![Styled Code 2](https://github.com/user-attachments/assets/e551a194-0734-4b3c-9935-03014b327408)

**Styled Code 3**: Sample Code to demonstrate adherence to standard coding guidelines.
  ![Styled Code 3](https://github.com/user-attachments/assets/35d4d139-81f8-4331-bb04-0599b38bfb40)

**Styled Code 4**: Displays implementations of functions.
  ![Styled Code 4](https://github.com/user-attachments/assets/c4323790-9319-42d5-b6c3-a75cd7387570)

**Styled Code 5**: Backend File Structure.

  ![Styled Code 5](https://github.com/user-attachments/assets/fc8af275-22de-4fa7-ba7c-c9a08144ebd4)

**Styled Code 6**: Frontend File Structure.

  ![Styled Code 6](https://github.com/user-attachments/assets/42a1b016-656b-4dec-bf65-618b097ac77c)

**The code includes sufficient comments to help other developers understand its functionality. Best styling practices were followed to ensure responsiveness on mobile devices, and inline styling was avoided to mitigate the risk of cross-scripting attacks.**

---

## 9. Code

**Repository URL**

Here is the link to the code repository where the complete project and its components can be accessed and reviewed:

- [Repository URL](https://github.com/indraneel316/project_1_part_2/tree/m2)

---

## 10. YouTube Video

**Demonstration Video**

Watch the demonstration video to see the NutriNinja application in action and learn more about its functionality:

- [Watch the Demonstration](https://youtu.be/nhGhUPueYtA?si=FwkaHAsKy0pBwvud)

---

## 11. Analytics

**Analytics Report**

View or download the analytics report to understand user interactions and application performance metrics:

- [Analytics Implementation.pdf](https://github.com/user-attachments/files/17995180/Analytics.Implementation.pdf)