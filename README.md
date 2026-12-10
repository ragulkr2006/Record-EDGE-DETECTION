### NAME: RAGUL K R <br>
### REG NO: 212224240123 <br> 
### Date: 6/11/2026

## EX. No. 6 : Record Edge Detection

## Aim:

To perform edge detection using Sobel, Roberts, Prewitt, Laplacian, and Canny edge detectors.

---

## Software Required

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (cv2)  
- NumPy  
- Matplotlib  

---

##  Algorithm:

### Step 1:
Import all the necessary modules for the program.

### Step 2:
Load an image using `cv2.imread()`.

### Step 3:
Convert the image to grayscale.

### Step 4:
Apply **Sobel operator** using OpenCV to detect edges.

### Step 5:
Apply **Prewitt operator** using custom kernels.

### Step 6:
Apply **Roberts operator** using custom kernels.

### Step 7:
Apply **Laplacian operator** using OpenCV.

### Step 8:
Apply **Canny edge detector** using OpenCV.

### Step 9:
Display all edge-detected images for comparison.

---

## Program : 

```
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = cv2.imread('surya.jpg')  # Replace with your image path
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
# Original Image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title('Original Image')
plt.axis('off')

sobel_x = cv2.Sobel(gray_image, cv2.CV_64F, 1, 0, ksize=5)  # Sobel in x direction
sobel_y = cv2.Sobel(gray_image, cv2.CV_64F, 0, 1, ksize=5)  # Sobel in y direction
sobel_combined = cv2.magnitude(sobel_x, sobel_y)  # Combine both directions
plt.imshow(sobel_combined, cmap='gray')
plt.title('Sobel Edge Detection')
plt.axis('off')

laplacian = cv2.Laplacian(gray_image, cv2.CV_64F)
plt.imshow(laplacian, cmap='gray')
plt.title('Laplacian Edge Detection')
plt.axis('off')

canny_edges = cv2.Canny(gray_image, 50, 150)
plt.imshow(canny_edges, cmap='gray')
plt.title('Canny Edge Detection')
plt.axis('off')  

```

## Developed By

- **Name:**  RAGUL K R
- **Register No:** 212224240123

---

## Output

<img width="367" height="506" alt="image" src="https://github.com/user-attachments/assets/a30091d6-b54b-4663-8d22-e7809e884385" />




###  Sobel Edge Detector
- Detects edges in horizontal and vertical directions  
- Produces gradient-based edge map

<img width="370" height="510" alt="image" src="https://github.com/user-attachments/assets/b5a08463-927d-4dc5-96a1-2a74e47245c4" />



###  Laplacian Edge Detector
- Detects edges using second-order derivatives  
- Highlights rapid intensity changes  
<img width="368" height="512" alt="image" src="https://github.com/user-attachments/assets/6831eef8-5d42-4cf9-b52f-a500e4c52f30" />



###  Canny Edge Detector
- Multi-stage edge detection  
- Produces clean and thin edges  

---
<img width="503" height="362" alt="image" src="https://github.com/user-attachments/assets/45fac96a-1a8b-4b8e-8055-55a45a538222" />



## Result:

Thus, edges are successfully detected using Sobel, Prewitt, Roberts, Laplacian, and Canny edge detection techniques. Each method highlights edges differently based on gradient and intensity variations, improving feature extraction and analysis.
