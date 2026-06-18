# Course Transfer Planner — Documentation

**Student:** Zurab Chanturidze  
**Current Program:** Computer Science  
**University:** Ilia State University  

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [How to Use](#how-to-use)
3. [Course List](#course-list)
4. [Equivalency Algorithm](#equivalency-algorithm)
5. [Improvement Plan — Automatic Syllabus Comparison](#improvement-plan)

---

## Project Overview

This is a single-page web application built with HTML, CSS, and JavaScript. It helps a Computer Science student plan an academic transfer by showing which of their completed courses correspond to courses in a target program.

The app supports transfer to three programs:

- Computer Engineering
- Electrical and Electronics Engineering
- Civil Engineering

---

## How to Use

1. Open `index.html` in any modern web browser.
2. The page automatically displays your full course list with pass/fail status.
3. Use the **dropdown menu** to select the program you wish to transfer to.
4. Click the **Transfer** button.
5. An equivalency table appears below, showing which of your passed courses match courses in the target program.

---

## Course List

The table below lists all courses included in the application:

| Course Name | Passed |
|---|---|
| Academic Techniques (ENG) | Yes |
| Basics of Physics II (ENG) | Yes |
| Calculus I (ENG) | Yes |
| English Language Course C1-1 (ENG) | Yes |
| English Language Course C1-2 (ENG) | Yes |
| Introduction to Modern Thought I (ENG) | Yes |
| Introduction to Modern Thought II (ENG) | Yes |
| Introduction to Programming (ENG) | Yes |
| Algorithms and Data Structures (ENG) | Yes |
| Basics of Physics I (including Lab) (ENG) | Yes |
| Calculus II (ENG) | Yes |
| Calculus III (ENG) | Yes |
| Computational Linguistics (ENG) | Yes |
| Computational and Statistical Methods (ENG) | Yes |
| Computer Organization (ENG) | Yes |
| Computer and Data Networks (ENG) | Yes |
| Computer and Society (ENG) | No |
| Cyberlaw and Ethics (ENG) | Yes |
| Databases and Information Systems (ENG) | Yes |
| Design Patterns (ENG) | Yes |
| DevOps Technologies (ENG) | No |
| Distributed and Parallel Computing (ENG) | Yes |
| Drones (ENG) | Yes |
| Elements of Computational Complexity (ENG) | No |
| Functional Programming (ENG) | No |
| IT Project Management (ENG) | Yes |
| Introduction to Artificial Intelligence (ENG) | No |
| Introduction to Cyber Security (ENG) | Yes |
| Introduction to Linear Algebra (ENG) | Yes |
| Introduction to Operating Systems (ENG) | Yes |
| Introduction to Machine Learning (ENG) | Yes |
| Mathematical Foundation of Computing (ENG) | Yes |
| Mobile Applications Development (ENG) | Yes |
| Nand2Tetris (ENG) | No |
| Object Oriented Programming (ENG) | Yes |
| Principles of Numerical Methods (ENG) | Yes |
| Programming Languages (ENG) | Yes |
| Web Programming (ENG) | No |
| Software Engineering (ENG) | Yes |
| Computer Graphics (ENG) | Yes |
| Theory of Computation (ENG) | Yes |
| Human-Computer Interaction (ENG) | Yes |
| Cloud Computing (ENG) | Yes |

---

## Equivalency Algorithm

The equivalency logic is based on **manual rule-based matching** using the following principles:

### Rules Applied

1. **Exact name match** — If a course has the same name in both programs (e.g. "Calculus I"), it is considered a direct equivalent.

2. **Topic-based match** — If courses cover the same subject area but have different names, they are matched by topic. For example:
   - `Introduction to Linear Algebra (ENG)` → `Linear Algebra (ENG)`
   - `Computational and Statistical Methods (ENG)` → `Probability and Statistics (ENG)`
   - `Computer Organization (ENG)` → `Digital Systems (ENG)` (in EEE)

3. **Domain relevance** — Courses are only matched to programs where the topic is relevant:
   - Programming courses match well to Computer Engineering but not to Civil Engineering.
   - Physics and Math courses match to all engineering programs.
   - Specialized CS courses (e.g. Machine Learning, Design Patterns) are marked `N/A` in unrelated programs.

4. **General/language courses** — Courses like English, Academic Techniques, and Modern Thought are matched across all programs since they are university-wide requirements.

5. **No match → N/A** — If no reasonable equivalent exists, the second column shows `N/A`.

### Summary Table of Logic

| Condition | Result |
|---|---|
| Same course name | Direct match |
| Same topic, different name | Renamed equivalent |
| Related topic, partial overlap | Closest course name |
| Unrelated domain | N/A |
| Course not passed | Excluded from table |

---

## Improvement Plan

### Automatic Syllabus Comparison Using AI

This chapter describes a future improvement: an algorithm that **automatically** compares course syllabi and generates an equivalency table — without any manual mapping.

---

### Problem

Manual equivalency mapping is:
- Time-consuming and subjective
- Hard to scale across many programs
- Prone to human error or missed matches

---

### Proposed Algorithm

The algorithm works in four stages:

#### Stage 1 — Syllabus Collection

```
For each course in Program A and Program B:
  1. Fetch the PDF or HTML syllabus from the university website
  2. Extract the text content (use PDF parser or web scraper)
  3. Store as: { courseName, programName, syllabusText }
```

#### Stage 2 — Text Preprocessing

```
For each syllabus:
  1. Remove stopwords (the, and, of, ...)
  2. Normalize text (lowercase, remove punctuation)
  3. Extract key sections: Learning Outcomes, Topics, Prerequisites
```

#### Stage 3 — AI-Based Similarity Comparison

This is the core step. Each course syllabus from Program A is compared to every course in Program B using an AI language model:

```
For each course_A in Program A:
  For each course_B in Program B:
    prompt = """
      Course A: {course_A.name}
      Syllabus A: {course_A.syllabusText}

      Course B: {course_B.name}
      Syllabus B: {course_B.syllabusText}

      On a scale of 0 to 1, how equivalent are these two courses?
      Consider: topics covered, learning outcomes, prerequisites.
      Return only a number.
    """
    similarity_score = AI_model(prompt)
    store(course_A, course_B, similarity_score)
```

#### Stage 4 — Build Equivalency Table

```
For each course_A:
  best_match = course_B with highest similarity_score
  if best_match.score >= threshold (e.g. 0.75):
    equivalency[course_A] = best_match
  else:
    equivalency[course_A] = "N/A"
```

---

### Why AI Helps

Traditional keyword matching misses conceptual similarity. For example:

- `"Mathematical Foundation of Computing"` and `"Discrete Mathematics"` share few exact words, but an AI model understands they cover the same topics (logic, sets, graphs, proofs).
- `"Computational and Statistical Methods"` and `"Probability and Statistics"` — different names, same content. AI detects this easily.

A large language model (like Claude or GPT) can read both syllabi holistically and judge equivalency the way a human academic committee would — but at scale, in seconds, across hundreds of courses.

---

### Expected Output

The automatic system would produce a table like:

| CS Course | Target Program Course | Similarity Score |
|---|---|---|
| Calculus I | Calculus I | 0.99 |
| Algorithms and Data Structures | Algorithms and Data Structures | 0.97 |
| Mathematical Foundation of Computing | Discrete Mathematics | 0.85 |
| Introduction to Machine Learning | N/A | 0.41 |

---

### Technologies Needed

| Component | Tool |
|---|---|
| Syllabus fetching | Python `requests` + `BeautifulSoup` |
| PDF parsing | `PyMuPDF` or `pdfplumber` |
| AI comparison | Anthropic Claude API or OpenAI API |
| Frontend display | HTML/JavaScript (same as current app) |

---

### Conclusion

The AI-powered syllabus comparison system would make transfer planning faster, fairer, and more accurate. Instead of relying on one person's judgment, it leverages the reasoning power of large language models to match courses based on actual content — turning a weeks-long manual process into an automated report generated in minutes.
