# Exp-10--IMPLEMENTATION-OF-OPENING-AND-CLOSING

## Name - YOGESH.S
## Register Number - 212224230311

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

<img width="512" height="507" alt="image" src="https://github.com/user-attachments/assets/2a8f714c-fe2a-4c86-91d9-2fe07fcb2a13" />


### Display the result of Opening

<img width="512" height="505" alt="image" src="https://github.com/user-attachments/assets/31f12f14-d363-4782-8897-6de53bf7dbf9" />


### Display the result of Closing

<img width="490" height="510" alt="image" src="https://github.com/user-attachments/assets/dc413bcb-d74c-4d80-8744-3423828dad60" />


## Result
Thus the Opening and Closing operation is used in the image using python and OpenCV.
