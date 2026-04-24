# BFHL Full Stack Project

A full-stack application that processes hierarchical relationships from node inputs and visualizes them in a structured format.

---

## Live Demo

* **Frontend:** [https://bfhl-frontend-five-flame.vercel.app](https://bfhl-frontend-five-flame.vercel.app)
* **Backend:** [https://bfhl-backend-dlx9.onrender.com](https://bfhl-backend-dlx9.onrender.com)

---

## Problem Overview

The application accepts a list of node relationships in the format:

```
A->B, A->C, B->D
```

It processes them to:

* Build hierarchical trees
* Detect cycles
* Identify invalid inputs
* Remove duplicate edges
* Generate structured output

---

## Key Features

* Input validation (strict format `X->Y`)
* Duplicate edge detection
* Invalid entry handling
* Tree construction using DFS
* Cycle detection using graph traversal
* Summary generation (trees, cycles, largest root)
* Clean UI with structured visualization

---

## Tech Stack

### Frontend

* HTML, CSS, JavaScript
* Hosted on **Vercel**

### Backend

* Node.js
* Express.js
* Hosted on **Render**

---

## Project Structure

```
bfhl-fullstack/
│
├── backend/
│   ├── index.js
│   ├── package.json
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│
└── README.md
```

---

## API Specification

### Endpoint

```
POST /bfhl
```

### Request Body

```json
{
  "data": ["A->B", "A->C", "B->D"]
}
```

### Response Includes

* `user_id`
* `email_id`
* `college_roll_number`
* `hierarchies`
* `invalid_entries`
* `duplicate_edges`
* `summary`

---

## Approach

### 1. Input Processing

* Trim and validate each entry
* Separate valid and invalid inputs

### 2. Duplicate Handling

* Store unique edges
* Track repeated edges

### 3. Graph Construction

* Build adjacency list
* Track in-degrees

### 4. Component Separation

* Split graph into independent components

### 5. Cycle Detection

* DFS-based detection
* Mark cyclic components

### 6. Tree Building

* Build hierarchy from root nodes
* Compute depth using DFS

### 7. Summary Generation

* Count trees and cycles
* Identify largest tree root

---

## Testing

Tested using:

* Postman (API validation)
* Browser (UI testing)

### Sample Input

```
A->B, A->C, B->D
```

---

## Edge Cases Handled

* Invalid formats (`hello`, `1->2`)
* Self-loops (`A->A`)
* Duplicate edges
* Cyclic graphs
* Multiple independent trees

---

## Notes

* CORS is enabled for cross-origin requests
* Backend response time < 3 seconds
* No hardcoded responses

---

## Author

**Sundaram Pandey**
