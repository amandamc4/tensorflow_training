# E-commerce Recommendation System with TensorFlow.js

This project is a browser-based demo that shows how an AI recommendation system can be built with JavaScript and TensorFlow.js. It loads sample user and product data, trains a small neural network in a Web Worker, and uses that model to suggest products that are likely to match each user’s interests.

## What this project does

The application demonstrates an end-to-end machine learning flow for e-commerce:

- loads product and user datasets from the `data/` folder
- encodes user and product features into numeric vectors
- trains a TensorFlow.js model to predict purchase compatibility
- runs recommendations in the browser without a backend server
- visualizes the model training experience with `tfjs-vis`

This is a practical example of AI in the frontend: training data, model inference, and recommendation logic all run in the browser.

## Main technologies

### AI / Machine Learning

- TensorFlow.js (`@tensorflow/tfjs`) for training and inference
- TensorFlow.js Vis (`@tensorflow/tfjs-vis`) for visualization support
- A Web Worker (`src/workers/modelTrainingWorker.js`) to train the model off the main thread

### Data and development tooling

- JSON files in `data/` as sample training data
- `browser-sync` for local development and live preview

## AI approach used in this project

The recommendation model is built around a simple neural network:

1. User and product data are converted into numeric feature vectors.
2. The model learns relationships between a user profile and products they may like.
3. The training process uses labeled examples from purchase history.
4. After training, the model predicts a recommendation score for each product.

This makes the project a lightweight example of how AI-powered recommendations can be implemented in the browser using TensorFlow.js.

## Project structure

- `index.html` — main page
- `src/index.js` — app bootstrap and controller wiring
- `src/controller/` — UI and training flow controllers
- `src/service/` — data access and storage helpers
- `src/view/` — rendering logic
- `src/workers/modelTrainingWorker.js` — TensorFlow.js training and recommendation logic
- `data/` — sample JSON datasets used for training and rendering

## Build and run

### 1. Install dependencies

```bash
npm install
```

### 2. Start the development server

```bash
npm start
```

This launches the app with BrowserSync on:

- http://localhost:3000

### 3. Open the app

Open the URL above in your browser to interact with the recommendation demo.

## Notes

- The project is designed as a learning/demo application.
- The TensorFlow model runs client-side, which makes it easy to experiment with AI in the browser.
- The training process uses sample data from `data/users.json` and `data/products.json`.

## Recommended next steps

- improve the recommendation model with more training data
- add product ranking and explanation details
- connect this frontend to a real backend API for production use
