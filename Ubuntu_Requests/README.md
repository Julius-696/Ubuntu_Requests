# Ubuntu-Inspired Image Fetcher

## Overview
The Ubuntu-Inspired Image Fetcher is a Python script designed to connect to the global community of the internet by fetching and organizing shared images. Inspired by the Ubuntu philosophy of community and respect, this tool allows users to download images from provided URLs and store them in a dedicated directory for later appreciation.

## Purpose
This project serves as a practical tool for users who wish to collect images from the web mindfully. It emphasizes the importance of community sharing and provides a simple interface for downloading images while handling potential errors gracefully.

## Features
- Prompts the user for an image URL.
- Creates a directory called `Fetched_Images` if it doesn't already exist.
- Downloads the image from the provided URL using the `requests` library.
- Saves the image in binary mode with an appropriate filename.
- Handles HTTP errors and other exceptions gracefully.

## How to Use
1. Clone the repository to your local machine.
2. Navigate to the project directory.
3. Install the required dependencies by running:
   ```
   pip install -r requirements.txt
   ```
4. Run the image fetcher script:
   ```
   python fetcher.py
   ```
5. When prompted, enter the URL of the image you wish to download.

## Directory Structure
```
Ubuntu_Requests
├── Fetched_Images          # Directory for storing downloaded images
├── fetcher.py              # Main script for fetching images
├── requirements.txt        # List of dependencies
└── README.md               # Project documentation
```

## Contributing
Contributions are welcome! If you have suggestions for improvements or additional features, feel free to open an issue or submit a pull request.

## License
This project is open-source and available under the MIT License.