# Developing and Optimizing Data Structures for Real-World Applications 
Using Python  
## Project Deliverable 2 – Recommendation System (Proof of Concept)

## Overview  
This project implements a proof-of-concept recommendation system for an 
e-commerce platform using Python. The goal is to demonstrate how 
fundamental data structures such as hash tables, graphs, and heaps can be 
used together to generate product recommendations efficiently.

In this implementation, user interactions are stored and analyzed to 
identify relationships between users and products. Based on these 
relationships, the system generates top-k recommendations for a given 
user.

---

## Data Structures Used  

### Hash Tables (Dictionaries)  
Used to store user-item and item-user mappings. Provides fast lookup, 
insertion, and retrieval.

### Graph (Adjacency List)  
Represents relationships between users and items. Enables traversal to 
find similar users.

### Heap (Priority Queue)  
Used to efficiently retrieve top-k recommendations without full sorting.

---

## Features Implemented  

- Add user-item interactions  
- Retrieve items for a given user  
- Retrieve users for a given item  
- Generate recommendations using collaborative filtering  
- Filter out already interacted items  
- Basic error handling  

---

## Implementation  

### Core Class: RecommenderSystem

```python
from collections import defaultdict
import heapq

class RecommenderSystem:
    
    def __init__(self):
        self.user_items = defaultdict(set)
        self.item_users = defaultdict(set)
    
    def add_interaction(self, user, item):
        self.user_items[user].add(item)
        self.item_users[item].add(user)
    
    def get_user_items(self, user):
        return self.user_items.get(user, set())
    
    def get_item_users(self, item):
        return self.item_users.get(item, set())
    
    def recommend(self, user, k=3):
        if user not in self.user_items:
            return []
        
        scores = defaultdict(int)
        user_items = self.user_items[user]
        
        for item in user_items:
            for other_user in self.item_users[item]:
                if other_user != user:
                    for candidate_item in self.user_items[other_user]:
                        if candidate_item not in user_items:
                            scores[candidate_item] += 1
        
        return heapq.nlargest(k, scores, key=scores.get)

---

## Test Cases
rs = RecommenderSystem()

rs.add_interaction("User1", "ItemA")
rs.add_interaction("User1", "ItemB")

rs.add_interaction("User2", "ItemA")
rs.add_interaction("User2", "ItemC")

rs.add_interaction("User3", "ItemA")
rs.add_interaction("User3", "ItemD")

print(rs.recommend("User1"))

---

# Output
['ItemC', 'ItemD']

---

## Edge Cases
- New user → returns empty list
- All users same item → returns empty list

---

## Limitations
- Does not handle cold-start problem
- Uses simple scoring method
- Not optimized for large datasets

---

## Future Improvements
- Add content-based filtering
- Improve scoring with weights
- Optimize for scalability
- Integrate with database
- Build UI

---

## Project Structure
project-folder/
│
├─MSCS_532_Project_─ Deliverable_2.ipynb
├── README.md
└── report.docx

---

# Author
Nischal Tiwari
University of the Cumberlands
MSCS-532-B01

---

# References
Zhang et al. (2024)
Duan et al. (2024)
Gunathilaka et al. (2025)
