# Ex05 Image Carousel
## Date:30-11-26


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
<h1>App.jsx</h1>

```

import React, { useState, useEffect } from "react";
import "./App.css";

function App() {

  const wonders = [
    {
      name: "Great Wall of China",
      image: "https://images.unsplash.com/photo-1508804185872-d7badad00f7d?w=1000"
    },
    {
      name: "Petra, Jordan",
      image: "https://images.unsplash.com/photo-1579606032821-4e6161c81bd3?w=1000"
    },
    {
      name: "Christ the Redeemer, Brazil",
      image: "https://images.unsplash.com/photo-1483729558449-99ef09a8c325?w=1000"
    },
    {
      name: "Machu Picchu, Peru",
      image: "https://images.unsplash.com/photo-1526392060635-9d6019884377?w=1000"
    },
    {
      name: "Chichen Itza, Mexico",
      image: "https://images.unsplash.com/photo-1518638150340-f706e86654de?w=1000"
    },
    {
      name: "Colosseum, Italy",
      image: "https://images.unsplash.com/photo-1552832230-c0197dd311b5?w=1000"
    },
    {
      name: "Taj Mahal, India",
      image: "https://images.unsplash.com/photo-1564507592333-c60657eea523?w=1000"
    }
  ];

  const [currentIndex, setCurrentIndex] = useState(0);

  // Function to display the next image
  const nextImage = () => {
    setCurrentIndex((prevIndex) =>
      (prevIndex + 1) % wonders.length
    );
  };

  // Function to display the previous image
  const previousImage = () => {
    setCurrentIndex((prevIndex) =>
      (prevIndex - 1 + wonders.length) % wonders.length
    );
  };

  // Automatic image rotation
  useEffect(() => {
    const timer = setInterval(() => {
      setCurrentIndex((prevIndex) =>
        (prevIndex + 1) % wonders.length
      );
    }, 3000);

    return () => clearInterval(timer);
  }, []);

  return (
    <div className="main-container">

      <h1>✨ Image Carousel ✨</h1>

      <h3>Seven Wonders of the World</h3>

      <div className="carousel-card">

        <img
          src={wonders[currentIndex].image}
          alt={wonders[currentIndex].name}
        />

        <h2>{wonders[currentIndex].name}</h2>

        <div className="buttons">

          <button onClick={previousImage}>
            ◀ Previous
          </button>

          <button onClick={nextImage}>
            Next ▶
          </button>

        </div>

        <p>
          Image {currentIndex + 1} of {wonders.length}
        </p>

      </div>

    </div>
  );
}

export default App;
```

<h1>App.css</h1>

```

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
}

.main-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #142033, #294563);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 15px;
}

h1 {
  color: white;
  font-size: 30px;
  margin-bottom: 8px;
  text-align: center;
}

h3 {
  color: #b9e9ff;
  font-size: 17px;
  margin-bottom: 25px;
}

.carousel-card {
  width: 570px;
  max-width: 100%;
  background: #1e2b3e;
  padding: 15px;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.6);
}

.carousel-card img {
  width: 100%;
  height: 270px;
  object-fit: cover;
  border-radius: 7px;
  box-shadow: 0 3px 8px rgba(0, 0, 0, 0.5);
}

.carousel-card h2 {
  color: white;
  font-size: 20px;
  margin: 18px 0;
}

.buttons {
  display: flex;
  justify-content: center;
  gap: 12px;
}

button {
  background: #32bdf0;
  color: #071a2b;
  border: none;
  padding: 12px 20px;
  border-radius: 6px;
  font-size: 14px;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  background: #149bd0;
  transform: scale(1.05);
}

.carousel-card p {
  color: #b9c9d8;
  font-size: 13px;
  margin-top: 15px;
}

@media (max-width: 600px) {
  h1 {
    font-size: 23px;
  }

  .carousel-card img {
    height: 210px;
  }

  .carousel-card h2 {
    font-size: 17px;
  }

  button {
    padding: 10px 14px;
  }
}
```

<h1>index.css</h1>

```

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body, #root {
  width: 100%;
  min-height: 100%;
}

body {
  min-width: 320px;
}

```

<h1>main.jsx</h1>

```

import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```


## OUTPUT
<img width="1535" height="770" alt="Screenshot 2026-11-30 101116" src="https://github.com/user-attachments/assets/2b2e59a7-487f-4dd0-ba37-011dcb91c0a4" />

<img width="1530" height="772" alt="Screenshot 2026-11-30 101203" src="https://github.com/user-attachments/assets/45c028b2-7ddd-4153-b4e2-5771758db881" />

<img width="1532" height="773" alt="Screenshot 2026-11-30 101227" src="https://github.com/user-attachments/assets/cca92df2-cd47-45c0-963f-c916b50a2bdf" />




## RESULT
The program for creating Image Carousel using React is executed successfully.


















.





.







.









.










.











.











.









.








.











.











.





.















.












.













.











.














.








.










.








.












.












.


















.












.







.




.









.















.













.
















.















.















.













.








.




















.




























.














.
















.









.





















.










.











.










.














.
.














.

.


















.



























.














.











.












.













.






















.



















.









.









.



.









..









.







.












.










.












.






.













.









.



















.



.














.














.

















.













.


























.












.













.






















.
















.


















.












.













.
.















.



























.













.



























.














.






























































.

















.





















.
.
