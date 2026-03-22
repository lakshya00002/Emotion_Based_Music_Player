# Emotion-Based Music Recommendation Project Documentation

## Project Overview
The Emotion-Based Music Recommendation Project (EBMP) is a system designed to recommend music tracks based on the user's detected emotions. The project leverages computer vision, machine learning, and web technologies to provide personalized music recommendations.

---

## Code Implementation Design

### 1. **Data Handling**
   - **File**: `muse_v3_modified.csv`
   - **Purpose**: Contains metadata about music tracks, including emotional tags, valence, arousal, and dominance scores.
   - **Processing**:
     - The CSV file is loaded using `pandas`.
     - Columns are filtered and renamed for easier access (`name`, `emotional`, `pleasant`, `link`, `artist`).
     - The dataset is sorted by emotional and pleasant scores and divided into subsets (`df_sad`, `df_fear`, `df_angry`, `df_neutral`, `df_happy`) for emotion-based sampling.

### 2. **Emotion Detection**
   - **File**: `haarcascade_frontalface_default.xml`
   - **Purpose**: Haarcascade classifier for detecting faces in video frames.
   - **Implementation**:
     - OpenCV is used to capture video frames and detect faces.
     - Detected faces are processed into grayscale images and resized to 48x48 pixels.
     - A pre-trained deep learning model predicts the emotion for each face.

### 3. **Deep Learning Model**
   - **Framework**: TensorFlow/Keras
   - **Architecture**:
     - Convolutional Neural Networks (CNNs) with layers for feature extraction and classification.
     - Final layer outputs probabilities for 7 emotions: Angry, Disgusted, Fearful, Happy, Neutral, Sad, Surprised.
   - **Weights**: Pre-trained weights loaded from `model.h5`.

### 4. **Music Recommendation**
   - **Logic**:
     - Detected emotions are processed to determine the most frequent emotions.
     - A sampling function (`fun`) selects music tracks from the dataset based on the detected emotions.
   - **Output**:
     - Recommended tracks are displayed with clickable links to their respective platforms.

### 5. **User Interface**
   - **Framework**: Streamlit
   - **Features**:
     - A button to start emotion detection.
     - Display of recommended songs with artist names and links.
     - Background styling using custom CSS.

---

## Framework/Roadmap

### Phase 1: Data Preparation
- Collect and preprocess the music metadata (`muse_v3_modified.csv`).
- Divide the dataset into subsets based on emotional tags.

### Phase 2: Emotion Detection
- Integrate OpenCV for face detection using Haarcascade.
- Develop a CNN model for emotion classification.
- Test the model with real-time video input.

### Phase 3: Music Recommendation
- Implement logic to map detected emotions to music tracks.
- Optimize the recommendation algorithm for diverse emotional combinations.

### Phase 4: User Interface
- Build a web-based interface using Streamlit.
- Add features for emotion scanning and displaying recommendations.

### Phase 5: Deployment
- Package the application for deployment.
- Ensure compatibility with various devices and platforms.

---

## Technology Stack

### 1. **Programming Language**
   - Python: Core language for data processing, machine learning, and web interface.

### 2. **Libraries and Frameworks**
   - **Data Handling**: `pandas`, `numpy`
   - **Computer Vision**: `OpenCV`
   - **Deep Learning**: `TensorFlow`, `Keras`
   - **Web Interface**: `Streamlit`

### 3. **Tools**
   - Haarcascade XML for face detection.
   - Pre-trained CNN model for emotion classification.

### 4. **Deployment**
   - Local deployment using Streamlit's built-in server.
   - Future scope for cloud deployment on platforms like AWS or Azure.

---

## Conclusion
The EBMP project combines advanced technologies to create a seamless and personalized music recommendation experience. By leveraging real-time emotion detection and a curated music dataset, the system provides users with music that resonates with their emotional state.