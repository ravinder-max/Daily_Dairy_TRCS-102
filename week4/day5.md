# Week 4 – Day 5

**Date: Friday, 17 July 2026**

# Deployment of a Machine Learning Application Using Streamlit and Streamlit Community Cloud

## Objective

To convert the developed Product Recommendation System into an interactive web application using Streamlit, integrate the recommendation model and supporting components, build an accessible application interface, resolve deployment-related issues, and deploy the complete project through Streamlit Community Cloud using GitHub.

## 1. Introduction to Streamlit

Streamlit is an open-source Python framework used to build interactive web applications, particularly for Data Science, Machine Learning and Data Analytics projects.

It allows developers to convert Python scripts and machine learning models into functional web applications without requiring extensive frontend development.

### Why Streamlit?

Streamlit provides several useful capabilities:

- **Rapid Development:** Build interactive applications directly using Python.
- **Data Visualization:** Display charts, graphs and analytical results.
- **Machine Learning Integration:** Integrate trained models and generate recommendations.
- **Interactive Components:** Add buttons, selection boxes, text inputs and other controls.
- **Deployment Support:** Publish applications through Streamlit Community Cloud.

## 2. Introduction to the Product Recommendation System

The Product Recommendation System is a machine learning-based application designed to suggest relevant products to users based on their preferences, product characteristics and similarity between products.

The system helps users discover products without manually searching through a large collection.

### 2.1 Recommendation Approaches

**1. Content-Based Filtering**

Content-Based Filtering recommends products that are similar to the products selected or liked by the user.

It uses product information such as category, brand, description, price and other available attributes.

**2. Collaborative Filtering**

Collaborative Filtering recommends products based on the preferences and purchasing behaviour of other users with similar interests.

It identifies patterns in user-product interactions.

**3. Hybrid Recommendation**

A Hybrid Recommendation System combines content-based and collaborative filtering approaches.

It uses both product characteristics and user interaction patterns to generate more relevant recommendations.

### 2.2 Similarity Calculation

Cosine Similarity can be used in content-based recommendation to measure the similarity between product feature vectors.

\[
Similarity(A,B)=\frac{A\cdot B}{\|A\|\|B\|}
\]

A higher cosine similarity indicates that two products have more similar feature representations.

The recommendation system can use these similarity scores to retrieve the most relevant products.

## 3. Preparing the Application for Deployment

Before deployment, the Product Recommendation System is organized into an application structure that can be executed through Streamlit.

### 3.1 Main Application File

The primary application is developed in:

`app.py`

This file serves as the main entry point of the Streamlit application.

It contains the homepage, application layout, styling and project overview.

### 3.2 Machine Learning Components

The recommendation functionality is maintained separately from the main interface.

A separate Python module can be used to handle recommendation logic and load the trained model resources.

The supporting resources may include:

- Product dataset in CSV format.
- Preprocessed product information.
- Encoded product features.
- TF-IDF or feature-vector representations.
- Product similarity matrix.
- Saved machine learning models, if applicable.

### 3.3 Application Structure

The project can use a modular structure to separate the main application from its supporting components.

| Component | Purpose |
|---|---|
| `app.py` | Main homepage and application entry point |
| `recommender.py` | Product recommendation logic |
| `data/` | Stores the product dataset |
| `models/` | Stores trained models and supporting resources |
| Analytics Page | Displays product-related visualizations |
| Dataset Page | Allows exploration of product information |
| Model Comparison | Compares recommendation approaches |
| `assets/` | Stores CSS, images and other resources |

## 4. Developing the Streamlit Application Interface

The Streamlit interface is designed to provide an organized and interactive shopping experience.

### 4.1 Homepage

The homepage introduces the Product Recommendation System and presents an overview of its capabilities.

The application can highlight:

- Total number of products available.
- Different product categories.
- Recommendation techniques used.
- Product discovery functionality.
- Key features of the recommendation system.

### 4.2 Product Recommendation Interface

The recommendation section allows users to search for or select a product and obtain relevant recommendations.

The application can provide the following functionalities:

1. Product selection through a search or dropdown menu.
2. Display of selected product information.
3. Generation of similar product recommendations.
4. Display of recommended product names, images and available details.
5. Option to explore other recommended products.

The recommendation engine uses product features and similarity calculations to retrieve relevant products.

### 4.3 Analytics Page

The Analytics section provides visual insights into the product dataset through different charts and graphs.

It can include:

- Category-wise product distribution.
- Brand-wise product distribution.
- Price distribution.
- Product ratings analysis, if available.
- Popular product categories.
- Product availability analysis, if available.

### 4.4 Dataset Explorer

The Dataset section provides an interface for exploring the underlying product data.

It allows users to inspect product information such as:

- Product name.
- Product category.
- Brand.
- Price.
- Rating.
- Product description.

The available fields depend on the dataset used in the project.

### 4.5 Model Comparison

A separate section can be included to demonstrate the differences between the recommendation approaches.

The comparison can focus on:

- Content-Based Filtering.
- Collaborative Filtering.
- Hybrid Recommendation.

## 5. Styling and Customization

The application interface can be customized using CSS to improve its visual presentation and user experience.

A dedicated stylesheet can be maintained:

`assets/style.css`

CSS can be used to customize:

- Background colours and gradients.
- Navigation and page layout.
- Product cards.
- Buttons and search bars.
- Fonts and text formatting.
- Spacing and alignment.
- Product image presentation.

## 6. Preparing the Project for GitHub

Once the application is developed and tested locally, the project can be prepared for deployment through GitHub.

The following workflow is followed:

1. Review the application structure and supporting files.
2. Check the Python source files for syntax errors.
3. Verify that the required project files are included.
4. Update the application components.
5. Commit the changes to Git.
6. Push the updated project to the GitHub repository.

Example Git commands:

```bash
git status
git add .
git commit -m "Prepare Product Recommendation System deployment"
git push origin main
