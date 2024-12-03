### NutriNinja
---

### **1. Intro**

- **Application Name**: NutriNinja
- **Deployed Application URL**: [(https://frontend1-dot-nutrininja-443507.uw.r.appspot.com)](#)
- **Team Members:**
     - Tanu Priya - ki7085
     - Indraneel Parthasarathy - vo2786
     - Sri Vidya Rani Narala - oj1211

---

### **2. Description**

#### NutriNinja: Your Personal Cooking Assistant

---
#### **Introduction**

Welcome to **NutriNinja**, your one-stop solution for a personalized culinary experience! With NutriNinja, you can:

- Seamlessly integrate your Facebook account to access food photos.  
- Explore recipes using public URLs or manual uploads.  
- Redefine your cooking journey, one dish at a time!

---

#### **Key Features**

1. **Photo Access and Selection**  
   - Select food photos from your Facebook account, use a public URL, or upload images directly.

2. **Food Recognition**  
   - Leverages Google Vision API to identify and label food items in your photos.

3. **Recipe Suggestions**  
   - Powered by OpenAI API to provide personalized recipe recommendations based on identified food items.

4. **Interactive Recipe Exploration**  
   - View detailed recipes with step-by-step instructions for an exceptional cooking experience.

---

#### **Why NutriNinja?**

NutriNinja combines cutting-edge technology with a user-friendly design to bring the joy of cooking to everyone. Whether you're a seasoned chef or a beginner, our app makes exploring, preparing, and enjoying meals effortless and delightful.

---

#### **Join Our Culinary Revolution**

Join thousands of users creating delicious meals and making informed cooking decisions every day. With NutriNinja, you’re not just cooking—you’re embarking on a smarter, more personalized culinary journey.  

Click below to start your journey:  
**[[Explore Recipes](https://frontend1-dot-nutrininja-443507.uw.r.appspot.com)](#)**

--- 

### **3. Commit History and Issue Board Evolution**
- **Commit History screenshots**
  - ![image](https://github.com/user-attachments/assets/37a16a33-a29f-416f-81c7-f256536c3cb9)
  - ![image](https://github.com/user-attachments/assets/2c5fc89f-d78b-4fd4-a50f-bc9bc00af3ff)
  - ![image](https://github.com/user-attachments/assets/beaa1afd-f3c6-47ee-8b37-4b0063d5c62b)

  
- **Issue Board screenshots**
  - ![image](https://github.com/user-attachments/assets/9f5aea02-c1f9-493a-ad6a-104a0644e39b)
  - ![image](https://github.com/user-attachments/assets/18f83954-d34a-4260-8217-be5fb608f672)

### **4. Major Code Files**  

### **Frontend Components**

 - [userPhotos.jsx](https://github.com/indraneel316/project_2_group_1/blob/m2/frontend/src/pages/UserPhotos.jsx)
 - [tabContent.js](https://github.com/indraneel316/project_2_group_1/blob/m2/frontend/src/pages/TabContent.js)

#### **UserPhotos Component**
- **Purpose**: Manages the user experience for reviewing food photos, including uploading, analyzing, and managing photos.
- **Features**:
  - Displays photos in a grid format using `PhotoCard` components.
  - Fetches user-specific photos and saved analysis data from the backend.
  - Allows uploading new photos via `CustomUpload`.
  - Provides options to analyze selected photos, save results, and suggest recipes based on identified ingredients.
  - Includes modals for viewing photo details, managing ingredients, viewing recipe suggestions, and confirming photo removal.
  - Handles and displays error messages to the user.

#### **TabContent Component**
- **Purpose**: Displays the content for the active tab in the photo details modal.
- **Features**:
  - Supports three main tabs:
    - **Photo**: Displays the selected photo and enables photo analysis.
    - **Analysis**: Manages detected ingredients, custom ingredient addition, and dietary preferences.
    - **Recipe Suggestions**: Displays recipes generated based on ingredients and allows users to save analyzed data.
  - Includes an interactive interface for managing ingredients and dietary preferences.
  - Provides functionality to fetch and display recipe suggestions based on photo data.

---

### **Backend Components**

    - [filterFoodPhotos.js](https://github.com/indraneel316/project_2_group_1/blob/m2/backend/middleware/filterFoodPhotos.js)
    - [users.js](https://github.com/indraneel316/project_2_group_1/blob/m2/backend/routes/users.js)

#### **Express Router**
- **Purpose**: Provides API endpoints for managing user profiles, photos, and photo analysis data.
- **Endpoints**:
  - **PUT `/profile`**:
    - Updates user profile details such as name, email, and profile picture.
    - Stores updated information in Firestore.
  - **GET `/photos`**:
    - Fetches photos associated with a user based on their email.
  - **PUT `/add-photo/:email`**:
    - Validates whether a photo is food-related using the Google Vision API.
    - Uploads validated photos to an S3 bucket and associates them with the user's profile.
  - **POST `/save-results`**:
    - Saves or updates photo analysis data in Firestore.
  - **GET `/retrieve-results`**:
    - Retrieves saved photo analysis data for a user.
  - **DELETE `/remove-photo`**:
    - Removes a specific photo from a user's profile and updates Firestore records.

#### **Photo Processing Utilities**
- **Google Vision Integration**:
  - Utilizes the Vision API's `labelDetection` feature to identify food-related images.
  - Matches image labels with predefined food-related keywords to classify the content.
- **S3 Upload and Retrieval**:
  - Ensures photos are uniquely stored in an S3 bucket using SHA-256 hashes of image content.
  - Verifies if a photo already exists in S3 before uploading.
- **Helper Functions**:
  - **`filterFoodPhotos`**: Processes photo inputs and ensures only food-related images are stored in S3.
  - **`downloadImage`**: Downloads image content from a URL.
  - **`convertImageToBase64`**: Converts images to Base64 encoding for processing.

---

### **System Overview**
This system integrates a user-friendly frontend with a robust backend for managing food photos. The frontend provides an interactive interface for users to upload, analyze, and manage photos, while the backend handles data validation, storage, and retrieval efficiently. The Google Vision API and firestore storage enhance photo classification and secure storage, ensuring a seamless experience for users.

---

### **5. Demonstration of Application Working**

- **Home Page - This is our app's landing page :**
  - ![image](https://github.com/user-attachments/assets/62f67a1b-ce26-48f4-aaec-a32d8d7f7086)
- **About Page - Describes what our app does:**
  - ![image](https://github.com/user-attachments/assets/872dcb89-a279-4431-9f25-9c0891964746)
- **Contact Us - Users could submit any queries using Contact Us Form**
  - ![image](https://github.com/user-attachments/assets/97edf5ea-01cb-4bc4-a470-174770bc6eab)
- **Sign-in - Already existing user sign-in form**
  - ![image](https://github.com/user-attachments/assets/566bf1b9-1be5-435b-9b04-c01344875709)
- **Sign-up - New user sign up form**
  - ![image](https://github.com/user-attachments/assets/96bc714b-7f1c-450c-8901-c03a4a6de2e1)
- **UI after user sign's in- providing user to sign out**
  - ![image](https://github.com/user-attachments/assets/5e09ca05-46dd-4d4b-8f45-ed6422e2b7cf)
- **Dashboard - Main Component where user's could upload an image and get the recipe analysis**
  - ![image](https://github.com/user-attachments/assets/698505e8-8755-4c4f-96bd-edc0cb0dde2c)
- **Picture depicting after food image upload. Here the user is also given a choice to change the uploaded image**
  - ![image](https://github.com/user-attachments/assets/0775c8c9-e35c-4e15-aeb1-b50d75a4e969)
- **Select the uploaded image and proceed clicking on analyze photo**
  - ![image](https://github.com/user-attachments/assets/80071f64-3252-4bd2-80d8-ee6bddfd2d25)
- **A loader is displayed to the user until the image is analyzed and response is fetched using the Google Vision Api**
  - ![image](https://github.com/user-attachments/assets/25fb5ef1-d93e-4afd-8341-7d6103cf5ca1)
- **User is displayed with the analyzed recipe ingredients. Furthermore, user could add extra ingredients of their choice**
  - ![image](https://github.com/user-attachments/assets/0706c09e-3050-4839-9171-777b05e347eb)
- **Additionally, user preferences such as diet, cuisine and allergens are taken into consideration**
  - ![image](https://github.com/user-attachments/assets/66b8b89e-7743-4d77-be22-72fa3b8ab26d)
- **Then once the user clicks on "Get Recipe Suggestion" button", recipe suggestions are fetched using the Open-ai api**
  - ![image](https://github.com/user-attachments/assets/047b258a-991e-4f84-b4f4-db8ede94b6f6)
- **User is provided with an option to save the recipe suggestion results**
  - ![image](https://github.com/user-attachments/assets/b6e49cdc-3f40-4ce4-b150-a8650d2f0def)
- **User is provided an option to delete the uploaded images**
  - ![image](https://github.com/user-attachments/assets/24ebbfcb-244b-42ee-a74c-f0024acf66c2)
- **Images depicting network calls :**
  - ![image](https://github.com/user-attachments/assets/0585eebe-873f-44b3-bed6-79affe8e967c)
  - ![image](https://github.com/user-attachments/assets/d6e65b7d-f915-42bc-bf64-5137f80a3f5e)
  - ![image](https://github.com/user-attachments/assets/1ee9b139-ce4a-42b3-aeb8-f5087868b19b)

  
- **Image Addition Demonstration**
  - Screenshot after adding a new image to Facebook and the resulting output :
     
  - ![image](https://github.com/user-attachments/assets/a353fd23-5be3-46a8-b71a-ce68b2ac67b1)
  - ![image](https://github.com/user-attachments/assets/0236f0d4-692e-4dc5-98ae-faa1298a08ce)
  - ![image](https://github.com/user-attachments/assets/e2ea60c7-c7f2-4369-b8f2-7d484792f464)
  - ![image](https://github.com/user-attachments/assets/b6f796fe-c332-4515-9a8c-3202d45aad56)


  
- **Database Data**
  - Screenshots of data stored in Google Firestore
  - ![image](https://github.com/user-attachments/assets/90821ded-174a-43b9-8d13-b8b2fc9cecb3)
  - ![image](https://github.com/user-attachments/assets/cf9560cc-1ccd-4d1d-baf5-65fa82b01c30)
  - ![image](https://github.com/user-attachments/assets/3c269e25-e8b4-48a2-bb96-7617922ab011)
  - ![image](https://github.com/user-attachments/assets/af499578-cfbe-4d7e-99cb-899b190798a7)
  - ![image](https://github.com/user-attachments/assets/67ea9ef4-7913-4f51-821f-5e0f78e0cef8)

  
- **Google Vision API Usage**
  - Screenshots showing API calls, responses, and outputs.
  - ![image](https://github.com/user-attachments/assets/e77e3880-f52a-43a2-b2da-0fd9391c5301)
  - ![image](https://github.com/user-attachments/assets/aca91cbc-8218-492c-80b9-d0aeeacac772)
  - ![image](https://github.com/user-attachments/assets/f5c051fc-c068-4f81-9636-e5419167e73d)
  - ![image](https://github.com/user-attachments/assets/272ebf5f-c31c-4811-95db-8fbb5dbd7ea7)


---

### **6. Google Database**

- **Part 1: Setup and Structure**

### Why Firestore for a Recipe-Generating App

Firestore is ideal for our app because it:

- **Supports Google Vision API**: Seamlessly integrates to store and process image analysis results (e.g., ingredient recognition).
- **Real-time Sync**: Enables live recipe updates for users.
- **NoSQL Flexibility**: Stores recipes efficiently as structured documents.
- **Scalable and Reliable**: Handles growing user data effortlessly.
- **Offline Access**: Lets users view and edit recipes without internet connectivity.
- **Secure Integration**: Works with Firebase Auth for user data security. 

Its versatility ensures smooth integration with Google Cloud tools, including Vision API, for a robust app experience.

### Structure of stored data:

  - ![image](https://github.com/user-attachments/assets/13fabb38-1992-4220-89e6-f021fefd7c3d)
  - ![image](https://github.com/user-attachments/assets/cf9560cc-1ccd-4d1d-baf5-65fa82b01c30)
  - ![image](https://github.com/user-attachments/assets/3c269e25-e8b4-48a2-bb96-7617922ab011)
  - ![image](https://github.com/user-attachments/assets/af499578-cfbe-4d7e-99cb-899b190798a7)
  - ![image](https://github.com/user-attachments/assets/67ea9ef4-7913-4f51-821f-5e0f78e0cef8)
  
- **Part 2: Data Operations**
  - **Data Addition**:
    Screenshot of UI & DB before new image upload :
    
  - ![image](https://github.com/user-attachments/assets/daa4c45b-a11e-4598-be28-9680a114355a)
  - ![image](https://github.com/user-attachments/assets/ccab52c3-bc96-4b90-992e-e786674319f6)
  
  Screenshot of UI & DB after new image upload :
    
  - ![image](https://github.com/user-attachments/assets/6f7558a1-16d8-4a03-964e-925f39edd09c)
  - ![image](https://github.com/user-attachments/assets/5359871d-2ead-4215-9eee-763474c0baa4)


  - **Data Updation**:

  Screenshot of UI & DB before analysis of food photo uploaded by the user:

  - ![image](https://github.com/user-attachments/assets/c08a8be7-b843-4856-a6c4-373abdde48dc)
  - ![image](https://github.com/user-attachments/assets/c5aeb941-cf79-44ce-b760-29a836a2fb86)


 Screenshot of UI & DB after analysis of food photo uploaded by the user:

  - ![image](https://github.com/user-attachments/assets/976ae296-2b29-4581-a55c-8cc9a6f9c04a)
  - ![image](https://github.com/user-attachments/assets/e510e5b9-88e9-44f6-901f-ba9b3a47f4f1)
  - ![image](https://github.com/user-attachments/assets/de7cf887-439d-43de-b78f-6ec36305f173)


  - **Data Deletion**: 

  Screenshot of UI & DB before deleting food photo :
    
  - ![image](https://github.com/user-attachments/assets/6f7558a1-16d8-4a03-964e-925f39edd09c)
  - ![image](https://github.com/user-attachments/assets/5359871d-2ead-4215-9eee-763474c0baa4)
  
  Screenshot of UI & DB after deleting food photo :
    
  - ![image](https://github.com/user-attachments/assets/5651f0b4-e91f-4ea1-9273-ecc267e03f3f)

  - ![image](https://github.com/user-attachments/assets/87e953b5-eda1-475b-bba9-f4bb62c5647e)


---

### **7. Code Styling, Comments and Structure**

#### Screenshots for reference:

  - ![image](https://github.com/user-attachments/assets/3f7b3916-252c-49f4-a464-8dbc9ddbe96a)
  - ![image](https://github.com/user-attachments/assets/e551a194-0734-4b3c-9935-03014b327408)
  - ![image](https://github.com/user-attachments/assets/35d4d139-81f8-4331-bb04-0599b38bfb40)
  - ![image](https://github.com/user-attachments/assets/c4323790-9319-42d5-b6c3-a75cd7387570)
  - ![image](https://github.com/user-attachments/assets/fc8af275-22de-4fa7-ba7c-c9a08144ebd4)
  - ![image](https://github.com/user-attachments/assets/42a1b016-656b-4dec-bf65-618b097ac77c)


  
- **The code includes sufficient comments to help other developers understand its functionality. Best styling practices were followed to ensure responsiveness on mobile devices, and inline styling was avoided to mitigate the risk of cross-scripting attacks.**

---

### **8. Code**

- **Repository URL**
  - [[Repo URL click here](https://github.com/indraneel316/project_1_part_2/tree/m2)](#)

---

### **9. YouTube Video**

      - [link](link)

---

### **10. Analytics**

- **Analytics Report**
  - [Analytics.pdf](Analytics.pdf)

---