# Ex05 Image Carousel
## Date: 08/12/2026

## AIM
To create a Image Carousel using React 

## ALGORITHM
### STEP 1 Initial Setup:
Input: A list of images to display in the carousel.

Output: A component displaying the images with navigation controls (e.g., next/previous buttons).

### Step 2 State Management:
Use a state variable (currentIndex) to track the index of the current image displayed.

The carousel starts with the first image, so initialize currentIndex to 0.

### Step 3 Navigation Controls:
Next Image: When the "Next" button is clicked, increment currentIndex.

If currentIndex is at the end of the image list (last image), loop back to the first image using modulo:
currentIndex = (currentIndex + 1) % images.length;

Previous Image: When the "Previous" button is clicked, decrement currentIndex.

If currentIndex is at the beginning (first image), loop back to the last image:
currentIndex = (currentIndex - 1 + images.length) % images.length;

### Step 4 Displaying the Image:
The currentIndex determines which image is displayed.

Using the currentIndex, display the corresponding image from the images list.

### Step 5 Auto-Rotation:
Set an interval to automatically change the image after a set amount of time (e.g., 3 seconds).

Use setInterval to call the nextImage() function at regular intervals.

Clean up the interval when the component unmounts using clearInterval to prevent memory leaks.

## PROGRAM
### App.jsx
```.jsx

import React from "react";
import Carousel from "./Carousel";

function App() {
    return (
        <div>
            <Carousel />
        </div>
    );
}

export default App;

```

### Carousel.jsx
```.jsx

import React, { useState, useEffect } from "react";
import "./Carousel.css";

function Carousel() {
    const images = [
        "https://picsum.photos/id/1015/800/400",
        "https://picsum.photos/id/1016/800/400",
        "https://picsum.photos/id/1018/800/400",
        "https://picsum.photos/id/1020/800/400"
    ];

    const [currentIndex, setCurrentIndex] = useState(0);

    const nextImage = () => {
        setCurrentIndex((currentIndex + 1) % images.length);
    };

    const prevImage = () => {
        setCurrentIndex(
            (currentIndex - 1 + images.length) % images.length
        );
    };

    useEffect(() => {
        const timer = setInterval(() => {
            setCurrentIndex(index => (index + 1) % images.length);
        }, 3000);

        return () => clearInterval(timer);
    }, []);

    return (
        <div className="carousel">
            <h2>Image Carousel</h2>

            <img src={images[currentIndex]} alt="Carousel" />

            <div className="controls">
                <button onClick={prevImage}>Previous</button>
                <button onClick={nextImage}>Next</button>
            </div>

            <div className="dots">
                {images.map((image, index) => (
                    <span
                        key={index}
                        className={currentIndex === index ? "active" : ""}
                        onClick={() => setCurrentIndex(index)}
                    >
                        ●
                    </span>
                ))}
            </div>
        </div>
    );
}

export default Carousel;

```

### Carousel.css
```.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html, body, #root {
    width: 100%;
    height: 100%;
}

body {
    overflow: hidden;
    font-family: Arial, sans-serif;
}

.carousel {
    width: 100vw;
    height: 100vh;
    position: relative;
    overflow: hidden;
    background: #000;
    padding: 0;
    margin: 0;
    border-radius: 0;
}

.carousel h2 {
    position: absolute;
    top: 30px;
    left: 0;
    width: 100%;
    z-index: 2;
    color: white;
    text-align: center;
    font-size: 30px;
    text-shadow: 2px 2px 5px black;
}

.carousel img {
    width: 80%;
    height: 90%;
    object-fit: contain;
    object-position: center;
    position: center;
    top: 0;
    left: 0;
}

.controls {
    position: absolute;
    top: 50%;
    width: 100%;
    display: flex;
    justify-content: space-between;
    padding: 0 25px;
    transform: translateY(-50%);
    z-index: 3;
}

.controls button {
    padding: 15px 22px;
    background: rgba(0, 0, 0, 0.6);
    color: white;
    border: 1px solid white;
    border-radius: 8px;
    cursor: pointer;
    font-size: 16px;
}

.controls button:hover {
    background: #2563eb;
}

.dots {
    position: absolute;
    bottom: 30px;
    width: 100%;
    text-align: center;
    z-index: 3;
}

.dots span {
    color: white;
    font-size: 25px;
    margin: 0 8px;
    cursor: pointer;
}

.dots span.active {
    color: #3b82f6;
}

```


## OUTPUT
<img width="1917" height="1147" alt="image" src="https://github.com/user-attachments/assets/9f24a6df-470e-422e-bc2c-986441921ade" />

<img width="1917" height="1145" alt="image" src="https://github.com/user-attachments/assets/123b89bb-2e81-4ce2-95e7-5039643ab1fc" />

<img width="1917" height="1147" alt="image" src="https://github.com/user-attachments/assets/19ec5461-a5ea-4dcd-a084-d2ba5f7c9be9" />

<img width="1917" height="1146" alt="image" src="https://github.com/user-attachments/assets/bb45f5d9-117f-4d8c-951f-21100fc46359" />



## RESULT
The program for creating Image Carousel using React is executed successfully.
