# Book Recommendation System

A book recommendation system built in Python using **collaborative filtering** and **cosine similarity**. The model analyzes user ratings to identify similar books and generate personalized recommendations.

## Features

- Data preprocessing and filtering
- User-book rating matrix creation
- Book similarity computation using cosine similarity
- Top 5 book recommendations based on user-selected titles
- Popular books ranking based on average rating and rating count

## Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn

## Dataset

This project uses the **Book Reccomendation Dataset** from Kaggle.

Dataset: http://kaggle.com/datasets/arashnic/book-recommendation-dataset

The following files are required:

- `Books.csv`
- `Ratings.csv`
- `Users.csv`

## Installation

Clone the repository:

```bash
git clone https://github.com/Purva1206/book_recommendation_system.git
cd book_recommendation_system
```

Install the required packages:

```bash
pip install pandas numpy scikit-learn
```

## Usage

Run the project:

```bash
python bookrec.py
```

Ensure the dataset files are located in the project directory before running the script.

## Project Structure

```
book_recommendation_system/
├── bookrec.py
├── README.md
├── requirements.txt
├── Books.csv
├── Ratings.csv
└── Users.csv
```

## Example Output

```
If you like "Harry Potter and the Sorcerer's Stone"

You might also like:

- Harry Potter and the Chamber of Secrets
- Harry Potter and the Prisoner of Azkaban
- The Hobbit
- The Fellowship of the Ring
- The Two Towers
```
