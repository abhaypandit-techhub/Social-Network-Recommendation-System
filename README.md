# Social Network Recommendation System

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Domain](https://img.shields.io/badge/Domain-Social%20Networks-green)

> A data-driven, pure-Python project that generates friend and page recommendations by analyzing social connections, mutual relationships, and shared interests in JSON datasets.

## Overview

The **Social Network Recommendation System** demonstrates core recommendation concepts used in social platforms. It processes user profiles, friend relationships, and liked pages to:

- Suggest people a user may know.
- Recommend pages based on shared interests.
- Clean and prepare raw social network data.
- Display structured user and page information.

The project is implemented as a sequence of Jupyter Notebooks and uses standard Python data structures, without external machine learning or graph libraries.

## Key Features

- **People-you-may-know recommendations** using mutual-friend analysis
- **Page recommendations** using collaborative interest patterns
- **JSON-based data loading** for simple and portable datasets
- **Data cleaning** for missing names, duplicate connections, inactive users, and duplicate pages
- **Priority ranking** based on the number of shared relationships or interests
- **Small and large dataset support** for testing and experimentation

## Recommendation Logic

### People You May Know

For a selected user, the system examines each direct friend's friend list and counts potential users who are:

- Not the selected user
- Not already a direct friend
- Connected through one or more mutual friends

Candidates are ranked by the number of mutual friends, with users having the highest count appearing first.

### Pages You Might Like

The system compares a user's liked pages with the liked pages of other users. It identifies pages that are popular among people with shared interests and ranks them based on the number of common pages.

## Project Structure

```text
Social-Network-Recommendation-System/
|-- README.md
`-- Social Network Recommendation System/
    |-- 01_load_display.ipynb
    |-- 02_cleaning.ipynb
    |-- 03_Pages_you_might_likes.ipynb
    |-- 04_People_you_may_know.ipynb
    |-- data.json
    |-- data_2.json
    |-- clean_data_2.json
    `-- massive_data.json
```

| Notebook | Purpose |
|---|---|
| `01_load_display.ipynb` | Loads JSON data and displays users and pages |
| `02_cleaning.ipynb` | Removes invalid records and duplicate values |
| `03_Pages_you_might_likes.ipynb` | Generates page recommendations |
| `04_People_you_may_know.ipynb` | Generates people recommendations using mutual connections |

## Technologies and Concepts

- **Language:** Python 3
- **Environment:** Jupyter Notebook
- **Data Format:** JSON
- **Core Concepts:** Sets, dictionaries, intersections, sorting, ranking, data cleaning
- **Recommendation Techniques:** Mutual-friend filtering and collaborative interest scoring

## Getting Started

### Prerequisites

- Python 3
- Jupyter Notebook or JupyterLab

### Installation

```bash
git clone https://github.com/abhaypandit-techhub/Social-Network-Recommendation-System.git
cd Social-Network-Recommendation-System
python -m pip install --upgrade pip
python -m pip install jupyter
```

### Run the Project

```bash
cd "Social Network Recommendation System"
jupyter notebook
```

Open the notebooks in numbered order:

1. `01_load_display.ipynb`
2. `02_cleaning.ipynb`
3. `03_Pages_you_might_likes.ipynb`
4. `04_People_you_may_know.ipynb`

Run each notebook with **Run All** to execute the complete workflow.

## Example Results

The large dataset contains **20 users** and **20 pages**.

For user **2**, the people recommendation notebook returns:

```text
[3, 4, 9]
```

The page recommendation notebook provides ranked page IDs for a selected user based on shared interests.

## Dataset

The JSON datasets are organized into two primary sections:

```json
{
  "users": [
    {
      "id": 1,
      "name": "Amit",
      "friends": [2, 3],
      "liked_pages": [101]
    }
  ],
  "pages": [
    {
      "id": 101,
      "name": "Python Developers"
    }
  ]
}
```

## Data Cleaning Rules

The cleaning workflow:

- Removes users with empty names
- Removes duplicate friend IDs
- Removes users with no friends and no liked pages
- Removes duplicate page records
- Writes the cleaned result to `clean_data_2.json`

## Limitations

- Recommendations depend entirely on the available dataset.
- Algorithms use simple count-based ranking rather than probabilistic or machine-learning models.
- The project does not include persistent storage or a web interface.
- Friend relationships and page preferences are treated as static data.

## Future Enhancements

- Add weighted ranking and configurable recommendation limits
- Incorporate common groups, locations, and interests
- Support larger datasets with graph libraries or database storage
- Add precision, recall, and ranking evaluation metrics
- Build a REST API or interactive web interface
- Persist recommendation history and user feedback

## Author

**Abhay Pandit**

- GitHub: [@abhaypandit-techhub](https://github.com/abhaypandit-techhub)
