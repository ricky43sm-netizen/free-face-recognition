<div align="center">
   <h1>Open Source Face Recognition SDK</h1>
   
</div>

## Welcome to the [MiniAiLive](https://www.viante.ai/)!
Check the likelihood that two faces belong to the same person. You will get a confidence score and thresholds to evaluate the similarity. Feel free to use our VianteAI Open Source Face Recognition Windows SDK.

> **Note**
>
> This SDK is fully on-premise, processing all happens on hosting server and no data leaves server and world Top 1 Free FaceSDK.

## Table of Contents

- [Installation Guide](#installation-guide)
- [API Details](#api-details)
- [Gradio Demo](#gradio-demo)
- [Python Test API Example](#python-test-api-example)

## FaceSDK Installation Guide

### Prerequisites

- Python 3.6+
- Windows
- CPU: 2 cores or more
- RAM: 8 GB or more

### Installation Steps

1. **Download the Face Recognition Windows Server Installer:**

> **Note**
>
> For smoother installation, pleast turn off all apps and install Face SDK Installer better to install right away after restarting.

   Download the Server installer for your operating system from the following link:
   
   [Download the On-premise Server Installer](https://drive.google.com/file/d/1d139Rm0NMYzQ8_XKho3u-qZrFprf2uAo/view?usp=drive_link)

2. **Install the On-premise Server:**

   Run the installer and follow the on-screen instructions to complete the installation.
   <div align="center">
      <img src="https://github.com/MiniAiLive/Open-Source-Face-Recognition-Windows/blob/main/images/1.png?raw=true" width="450" />
   </div>

3. **Verify Installation:**

   After installation, verify that the On-premise Server is correctly installed by checking the task manager:
   <div align="center">
      <img src="https://github.com/MiniAiLive/Open-Source-Face-Recognition-Windows/blob/main/images/3.png?raw=true" width="450" />
   </div>

## FaceSDK API Details

### Endpoint

- `POST http://127.0.0.1:8083/api/face_detect` Face Detection, Face Attributes API
- `POST http://127.0.0.1:8083/api/face_detect_base64` Face Detection, Face Attributes API
  
- `POST http://127.0.0.1:8083/api/face_match` Face Matching API
- `POST http://127.0.0.1:8083/api/face_match_base64` Face Matching API

### Request

- **URL:** `http://127.0.0.1:8083/api/face_detect`
- **Method:** `POST`
- **Form Data:**
  - `image`: The image file (PNG, JPG, etc.) to be analyzed. This should be provided as a file upload.
<img width="1049" alt="Screenshot 2024-07-16 at 5 12 01 AM" src="https://github.com/user-attachments/assets/e05be690-f474-4ad5-b800-ea64ee763461">

- **URL:** `http://127.0.0.1:8083/api/face_detect_base64`
- **Method:** `POST`
- **Raw Data:**
  - `JSON Format`:
    {
       "image": "--base64 image data here--"
    }
<img width="1049" alt="Screenshot 2024-07-16 at 5 11 34 AM" src="https://github.com/user-attachments/assets/70c50c55-3c39-4885-ab9f-8e0c34e525f0">

### Response

The API returns a JSON object with the recognized details from the input Face image. Here is an example response:
   <div align="center">
      <img src="https://github.com/user-attachments/assets/e05be690-f474-4ad5-b800-ea64ee763461" />
   </div>

## Gradio Demo

We have included a Gradio demo to showcase the capabilities of our Face Recognition SDK. Gradio is a Python library that allows you to quickly create user interfaces for machine learning models.

### How to Run the Gradio Demo

1. **Install Gradio:**

   First, you need to install Gradio. You can do this using pip:

   ```sh
   git clone https://github.com/MiniAiLive/FaceRecognition-Windows.git
   pip install -r requirement.txt
   cd gradio
   ```
2. **Run Gradio Demo:**
   ```sh
   python app.py
   ```
## Python Test API Example

To help you get started with using the API, here is a comprehensive example of how to interact with the Face Recognition API using Python. You can use API with another language you want to use like C++, C#, Ruby, Java, Javascript, and more

### Prerequisites

- Python 3.6+
- `requests` library (you can install it using `pip install requests`)

### Example Script

This example demonstrates how to send an image file to the API endpoint and process the response.

```python
import requests

# URL of the web API endpoint
url = 'http://127.0.0.1:8083/api/face_detect'

# Path to the image file you want to send
image_path = './test_image.jpg'

# Read the image file and send it as form data
files = {'image': open(image_path, 'rb')}

try:
    # Send POST request
    response = requests.post(url, files=files)

    # Check if the request was successful
    if response.status_code == 200:
        print('Request was successful!')
        # Parse the JSON response
        response_data = response.json()
        print('Response Data:', response_data)
    else:
        print('Request failed with status code:', response.status_code)
        print('Response content:', response.text)

except requests.exceptions.RequestException as e:
    print('An error occurred:', e)```

