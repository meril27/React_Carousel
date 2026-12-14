# Ex05 Image Carousel
## Date: 08.12.2026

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

```jsx

import React from "react";
import Carousel from "./Carousel";

function App() {
    return <Carousel />;
}

export default App;
```
### Carousel.jsx

```jsx

import React, { useState, useEffect } from "react";
import "./Carousel.css";

function Carousel() {
    const images = [
        {
            url: "https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1200",
            title: "Mountain Escape",
            description: "Discover the beauty of nature."
        },
        {
            url: "https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=1200",
            title: "Peaceful Lakes",
            description: "Find your moment of calm."
        },
        {
            url: "https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?w=1200",
            title: "Golden Sunrise",
            description: "Every day brings a new beginning."
        },
        {
            url: "https://images.unsplash.com/photo-1501785888041-af3ef285b470?w=1200",
            title: "Into the Wild",
            description: "Explore places beyond imagination."
        }
    ];

    const [currentIndex, setCurrentIndex] = useState(0);

    const nextImage = () => {
        setCurrentIndex((prev) => (prev + 1) % images.length);
    };

    const prevImage = () => {
        setCurrentIndex((prev) =>
            (prev - 1 + images.length) % images.length
        );
    };

    useEffect(() => {
        const timer = setInterval(nextImage, 3000);

        return () => clearInterval(timer);
    }, []);

    return (
        <div className="carousel-container">
            <h1>Explore the World</h1>
            <p className="heading-text">A collection of beautiful places</p>

            <div className="carousel">
                <img
                    src={images[currentIndex].url}
                    alt={images[currentIndex].title}
                    className="carousel-image"
                />

                <div className="image-overlay">
                    <h2>{images[currentIndex].title}</h2>
                    <p>{images[currentIndex].description}</p>
                </div>

                <button className="nav-btn prev" onClick={prevImage}>
                    &#10094;
                </button>

                <button className="nav-btn next" onClick={nextImage}>
                    &#10095;
                </button>
            </div>

            <div className="dots">
                {images.map((_, index) => (
                    <button
                        key={index}
                        className={currentIndex === index ? "dot active" : "dot"}
                        onClick={() => setCurrentIndex(index)}
                    />
                ))}
            </div>

            <p className="slide-count">
                {currentIndex + 1} / {images.length}
            </p>
        </div>
    );
}

export default Carousel;

```
### Carousel.css

```css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

.carousel-container {
    width: 100%;
    min-height: 100vh;
    background: linear-gradient(135deg, #101827, #202b45, #101827);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 30px 15px;
    font-family: Arial, sans-serif;
    color: white;
}

.carousel-container h1 {
    font-size: 36px;
    color: #a5d8ff;
    margin-bottom: 10px;
    text-align: center;
}

.heading-text {
    color: #b9c5d6;
    margin-bottom: 30px;
    text-align: center;
    font-size: 15px;
}

.carousel {
    width: 750px;
    max-width: 100%;
    height: 420px;
    position: relative;
    overflow: hidden;
    border-radius: 20px;
    box-shadow: 0 15px 40px rgba(0, 0, 0, 0.5);
    background: #202b45;
}

.carousel-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
}

.image-overlay {
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;
    padding: 40px 25px 25px;
    background: linear-gradient(
        transparent,
        rgba(0, 0, 0, 0.85)
    );
}

.image-overlay h2 {
    font-size: 28px;
    margin-bottom: 8px;
    color: white;
}

.image-overlay p {
    color: #e0e0e0;
    font-size: 15px;
}

.nav-btn {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    background: rgba(255, 255, 255, 0.85);
    color: #172033;
    border: none;
    width: 45px;
    height: 45px;
    border-radius: 50%;
    font-size: 20px;
    cursor: pointer;
    transition: 0.3s;
}

.nav-btn:hover {
    background: #a5d8ff;
    transform: translateY(-50%) scale(1.1);
}

.prev {
    left: 15px;
}

.next {
    right: 15px;
}

.dots {
    display: flex;
    gap: 12px;
    margin-top: 22px;
}

.dot {
    width: 11px;
    height: 11px;
    border-radius: 50%;
    border: none;
    background: #68758a;
    cursor: pointer;
    transition: 0.3s;
}

.dot.active {
    background: #a5d8ff;
    transform: scale(1.3);
}

.slide-count {
    color: #b9c5d6;
    margin-top: 15px;
    font-size: 14px;
}

@media (max-width: 600px) {
    .carousel-container h1 {
        font-size: 27px;
    }

    .carousel {
        height: 300px;
    }

    .image-overlay h2 {
        font-size: 22px;
    }

    .image-overlay p {
        font-size: 13px;
    }
}
```


## OUTPUT

<img width="1920" height="1200" alt="Screenshot 2026-12-14 120231" src="https://github.com/user-attachments/assets/a3b73f6a-5c18-4998-b314-cf3183b26e8c" />

<img width="1920" height="1200" alt="Screenshot 2026-12-14 120241" src="https://github.com/user-attachments/assets/5673b9b4-8c63-4df3-b913-2820a4a364e0" />

<img width="1920" height="1200" alt="Screenshot 2026-12-14 120253" src="https://github.com/user-attachments/assets/d7145d29-9aaa-43a9-8351-f27c6b86f67e" />

<img width="1920" height="1200" alt="Screenshot 2026-12-14 120300" src="https://github.com/user-attachments/assets/3fddaa63-cd1f-4433-80d7-ce4ad3b3e0ba" />

## RESULT
The program for creating Image Carousel using React is executed successfully.
