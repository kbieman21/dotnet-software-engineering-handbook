# Chapter 21 – Architecture Decisions & Trade-offs

This is the most important chapter in the handbook.

It is not about *how* to write code.  
It is about *why* the code is structured the way it is.

These are the questions that separate junior developers from senior ones in interviews.

---

## Core Decision Log

### 1. Why did we separate the solution into four projects?

**Decision:**  
Api + Application + Domain + Infrastructure

**Reasoning:**  
...

**Trade-offs:**  
...

### 2. Why didn’t we put business logic in the controller?

**Decision:**  
...

### 3. Why use interfaces?

**Decision:**  
...

### 4. Why use async/await everywhere?

**Decision:**  
...

### 5. Why use DTOs instead of exposing entities?

**Decision:**  
...

### 6. Why use dependency injection?

**Decision:**  
...

### 7. Why unit test the service layer instead of the controller?

**Decision:**  
...

### 8. Why choose offset pagination here, and when would keyset pagination be better?

**Decision:**  
...

### 9. When should you refactor?

**Decision:**  
...

---

## How to Use This Chapter

1. After finishing any other chapter, come here and write the “Why” behind the decisions you made.
2. Practice explaining each decision in under 90 seconds.
3. Update this file whenever you change the architecture of Employee Directory.
