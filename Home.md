# **Welcome to the Movie Recommendation System Wiki!**

This project is a content-based recommender using metadata and cosine similarity to suggest similar movies. Use the sidebar to explore how it works, how to run it, and how to contribute.

## Understanding the Algorithm
1. Collaborative filtering
Collaborative Filtering (CF) is a recommendation technique based on the idea:  
`Users who agreed in the past will likely agree again in the future.`  
Instead of relying on item features (like genres or cast), CF uses user behavior — like ratings, likes, or views — to recommend items.

2. KNN (K-Nearest Neighbors) is a simple, intuitive algorithm that finds the “K” closest points (neighbors) to a given data point.  
In Collaborative Filtering, KNN is used to find:  
- Users similar to the current user (User-Based CF), or
- Items (e.g., movies) similar to a selected item (Item-Based CF)
- We use Cosine Similarity as the distance metric to determine how similar users/items are.

## Proposed system
<p align="left">
  <img src="https://github.com/user-attachments/assets/59548624-b3fb-4411-ba84-61ac5c98e08f" width="600" />
</p>

## Feature Extraction from Ratings Matrix
This matrix is called a User-Item Interaction Matrix or Ratings Matrix. It’s the foundational structure used in collaborative filtering to discover patterns in user behavior.
<p align="left">
<img src="https://github.com/user-attachments/assets/3b30305f-72fe-4e58-972b-e9745dd10756" height="320", width ="600"/>
</p>

## Cosine Similarity
Cosine similarity is great for sparse data (like rating matrices) because it compares the angle between two vectors, not their magnitude.
<p align="left">
<img src="https://github.com/user-attachments/assets/ffabf701-7824-4e2d-b425-8742496a6a7b" width ="600"/>
</p>

## Accuracy Calculation
Accuracy calculation for recommendations provided by model
<p align="left">
<img src="https://github.com/user-attachments/assets/a6a67165-2715-41b6-9a7a-43807b5fae2f" width ="600"/>
</p>

## Conclusion

When building a movie recommendation system, with recommendation method—k-NN Collaborative Filtering,  provides highly personalised recommendations by analyzing user behaviour, making it effective for established users and movies with sufficient rating data.

## Limitations: 
- Cold-Start: Difficulty recommending for new users or movies.
- Low Diversity: Often suggests similar types of movies repeatedly.
