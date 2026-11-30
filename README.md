<img width="389" height="410" alt="download" src="https://github.com/user-attachments/assets/2f383fc8-ab75-42c4-85d3-7b98497c8bb7" /># Exp-10--IMPLEMENTATION-OF-OPENING-AND-CLOSING

## Name - SUBHASH V
## Register Number - 212224240163

## Aim
To implement Opening and Closing using Python and OpenCV.

## Software Required
- Anaconda
- Python 3.7
- OpenCV
## Algorithm:
### Step1:
Import the necessary packages

### Step2:
Create the Text using cv2.putText

### Step3:
Create the structuring element

### Step4:
Use Opening operation

### Step5:
Use Closing Operation

## Program:
```
# Import the necessary packages
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image

image = np.zeros((500, 500, 3), dtype=np.uint8)
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'YOGESH S', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create the structuring element
kernel = np.ones((3, 3), np.uint8)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')


# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')


# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)
# Display the result of Opening
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Closing Operation")
plt.axis('off')
```

## Output:

### Display the input Image

<img width="389" height="410" alt="download" src="https://github.com/user-attachments/assets/499250f6-ead7-4e72-854c-9f50890fa0ad" />



### Display the result of Opening

<img width="389" height="410" alt="download" src="https://github.com/user-attachments/assets/2120d71e-9a5c-49f4-990b-c74852711f7d" />


### Display the result of Closing

<img width="389" height="410" alt="download" src="https://github.com/user-attachments/assets/b3d531bc-6389-4bf8-9e6e-0a91919fd43f" />


## Result
Thus the Opening and Closing operation is used in the image using python and OpenCV.
