# Yahoo Music Recommender

Recommendation pipeline built for the AAI 627 Kaggle competition (Stevens Institute of Technology), as a group project by Ex-Machina Group.

## Problem
Given a user's listening history in the Yahoo Music dataset, recommend 3 tracks per user that they are most likely to rate highly.

## Approach
- Rule-based scoring pipeline in Python and NumPy - no machine learning framework, by design for this dataset's ID structure
- Step 1: match candidate tracks in the test set against each user's training history by track, album, artist, and genre IDs
- Step 2: score candidates with artist weighted 0.25 and genre weighted 0.05, then rank
- Output: answer.csv with the top 3 ranked tracks per user

## Files
- Yahoo Music_Rec.ipynb - the full pipeline notebook
- answer.csv - ranked predictions output

## Tools
Python, NumPy, Jupyter Notebook

## Limitations
Heuristic, ID-matching approach tuned to this competition's data structure. It does not use collaborative filtering embeddings or a learned model, and it will not generalize directly to catalogs without the same album/artist/genre hierarchy.
