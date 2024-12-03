Done By-  
Group 7  

Saksham Jain- dn5003  
Zeel Thakker- en7825  
Aryan - dc9128

---

# Project Proposal: Image-based Travel Recommendation System

## Purpose of the Application  
The Image-based Travel Recommendation System is designed to analyze user-uploaded images using the *Google Vision API* and recommend travel destinations based on the objects, scenes, and landmarks detected in the image. The application aims to provide personalized travel suggestions, helping users discover new places aligned with their preferences and visual content.

![WhatsApp Image 2024-10-28 at 17 45 49](https://github.com/user-attachments/assets/e9265e3e-318b-4035-bbcb-995ba4b1f681)

---

## Overview of the Application

### 1. User Input (Image Upload)  
- **Functionality**: Users log in to their account on the web application, where they can fetch their photos and data from Image Buddy.  

### 2. Image Analysis and Data Generation  
- **Process**: Once the image is uploaded, the application uses the **Google Vision API** to analyze the visual content. The API detects objects, landmarks, activities, and scenes within the image.  
- **Data Flow**: The results (labels) from the Vision API are then stored in Firebase, and these results are sent to the **Gemini LLM model** to generate personalized travel recommendations.  

### 3. Travel Recommendations (Generated Output)  
- **Functionality**: Based on the detected objects, scenes, or landmarks from the image, the system suggests relevant travel destinations.  
- The application displays these recommendations with basic details such as destination name and description, allowing users to save them for future reference.

### 4. Storage and Retrieval of Data  
- **Data Storage**: The analysis results (image labels) and travel recommendations are stored in Firebase. Each user’s data is uniquely associated with their profile, allowing for personalized history and easy retrieval in future sessions.  
- **Retrieval and Interaction**: Users can revisit their profile to view previous recommendations or images and manage (add/remove) saved destinations.

![uml](https://github.com/user-attachments/assets/ab4f3c43-83ec-4b17-abc9-10dc49149e21)

### 5. Output of the Application  
- **Primary Output**: A curated list of travel destinations based on the content of the uploaded image.  
- **Additional Features**:  
  - A "Save for Later" option to store travel suggestions.  
  - A "View More Details" button to expand on destination information.  
  - A dashboard for users to revisit their travel recommendations and review past analysis results.

---

## Database Structure (Backend)  
The database will consist of the following key tables:

### 1. Users  
- Stores user information (user ID, name, etc.).

### 2. Image Analysis Results  
- Stores labels returned by Google Vision API for each uploaded image.

### 3. Travel Recommendations  
- Stores suggested destinations for each analyzed image, along with metadata (name, description).

### 4. Saved Destinations  
- Stores user-selected destinations for future reference.

### Data Flow:  
1. User logs into Image Buddy → Data is fetched from the user’s account.  
2. Images are uploaded and stored in Firebase.  
3. Google Vision API analyzes the images and provides labels.  
4. The labels are sent to the **Gemini LLM model** to generate travel recommendations.  
5. The recommendations are displayed to the user, and they can be saved for future reference.

---

## Conclusion  
This application provides a highly personalized and interactive travel recommendation experience by leveraging advanced image analysis and powerful models like Gemini. The interface makes it easy for users to upload images, view curated recommendations, and save destinations for future use. All the data is securely stored in Firebase and easily retrievable, offering users a seamless experience as they explore new travel opportunities based on their visual preferences.
