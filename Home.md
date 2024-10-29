Done By-
Group 7

Saksham Jain- dn5003

Zeel thakker- en7825

Aryan - dc9128




# *Project Proposal: Image-based Travel Recommendation System*

## *Purpose of the Application*
The Image-based Travel Recommendation System is designed to analyze user-uploaded images (e.g., from Facebook) using the *Google Vision API* and recommend travel destinations based on the objects, scenes, and landmarks detected in the image. The application aims to provide personalized travel suggestions, helping users discover new places aligned with their preferences and visual content.
![WhatsApp Image 2024-10-28 at 17 45 49](https://github.com/user-attachments/assets/e9265e3e-318b-4035-bbcb-995ba4b1f681)

---

## *Overview of the Interface*

### *1. User Input (Image Upload)*
- *Functionality*: Users upload an image (e.g., a Facebook photo) to the system.
- *Interface Mockup*: A drag-and-drop area or file upload button allows users to upload images. The interface also provides instructions on acceptable file formats (JPEG, PNG, etc.) and a brief description of the application's functionality.

#### *Example UI (Mockup)*:
- A large image upload area with clear icons and text prompts.
- A button labeled "Analyze Image" or "Get Travel Recommendations" after uploading.

### *2. Image Analysis and Data Generation*
- *Process: Once the image is uploaded, the application uses the **Google Vision API* to analyze the visual content. The API detects objects, landmarks, activities, and scenes within the image.
- *Data Flow: The results (labels) from the Vision API are then stored in a structured format in the backend database. Each label corresponds to specific travel destinations, which are fetched via the **Google Places API*.
- *Database Interaction*: The analysis result (image labels and related metadata) is stored in the database, linked to the user profile for future retrieval.

### *3. Travel Recommendations (Generated Output)*
- *Functionality*: Based on the detected objects, scenes, or landmarks from the image, the system suggests relevant travel destinations.
- *Interface Mockup*:
  - A section of the interface displays recommended destinations, showing details like destination name, address, and rating.
  - Each suggestion includes an option to view more details (e.g., nearby attractions, reviews) or save the destination for future reference.

#### *Example UI (Mockup)*:
- A list of travel recommendations appears, with each entry showing:
  - Name of the destination.
  - Address and a brief description.
  - User rating (retrieved from Google Places).
  - A "Save" button to store the recommendation in the user's profile for future viewing.



### *4. Storage and Retrieval of Data*
- *Data Storage*: The analysis results (image labels) and travel recommendations are stored in a relational database. Each user’s data is uniquely associated with their profile, allowing for personalized history and easy retrieval in future sessions.
- *Retrieval and Interaction*: Users can revisit their profile to view previous recommendations or images. The system provides an interface to manage (add/remove) destinations they've saved for future travel planning.
![uml](https://github.com/user-attachments/assets/ab4f3c43-83ec-4b17-abc9-10dc49149e21)




### *5. Output of the Application*
- *Primary Output*: A curated list of travel destinations based on the content of the uploaded image.
- *Additional Features*:
  - A "Save for Later" option to store travel suggestions.
  - A "View More Details" button to expand destination information using Google Places data.
  - A dashboard that allows users to revisit their travel recommendations and review past analysis results.


---

## *Database Structure (Backend)*
The database will consist of the following key tables:

### *1. Users*
- Stores user information (user ID, name, etc.).

### *2. Image Analysis Results*
- Stores labels returned by Google Vision API for each uploaded image.

### *3. Travel Recommendations*
- Stores suggested destinations for each analyzed image, along with metadata (name, address, rating).

### *4. Saved Destinations*
- Stores user-selected destinations for future reference.

### *Data Flow*:
1. User uploads an image → Data sent to Google Vision API for analysis.
2. Image labels are stored in the *Image Analysis Results* table.
3. Travel destinations retrieved via Google Places API are stored in the *Travel Recommendations* table.
4. Users can save destinations, and the data is stored in the *Saved Destinations* table linked to their user profile.

---

## *Conclusion*
This application provides a highly personalized and interactive travel recommendation experience by leveraging advanced image analysis and Google’s powerful APIs. The interface makes it easy for users to upload images, view curated recommendations, and save destinations for future use. All the data is securely stored and easily retrievable, offering users a seamless experience as they explore new travel opportunities based on their visual preferences.
