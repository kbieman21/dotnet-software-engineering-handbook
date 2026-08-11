# Chapter 19 – Interview Questions

## Purpose

This chapter is a living collection of interview questions organized by the topics covered in this handbook.  
Every question should be answerable using knowledge and code from the Employee Directory project.

## How to Use

- Practice answering out loud
- Time yourself (especially Hard and Whiteboard questions)
- After answering, compare with the notes you write in the relevant chapter

---

### Architecture & Design
- Why did we separate the solution into four projects?
- Why didn’t we put business logic in the controller?
- Why use interfaces?
- Why use DTOs instead of returning entities?
- Why unit test the service layer instead of the controller?
- When should you refactor?

### Dependency Injection
- What is the difference between AddScoped, AddTransient, and AddSingleton?
- What is the Composition Root?

### Repository & Service Layer
- Why do repositories return entities while services return DTOs?
- Why inject interfaces instead of concrete classes?

### Entity Framework Core & Data Access
- Why choose offset pagination here, and when would keyset pagination be better?
- What is the difference between AsNoTracking and tracked queries?

### General / Behavioral
- Walk me through how a request flows from the controller to the database in your Employee Directory project.
- Tell me about a design decision you made and why you made it.

---

## Template for Adding New Questions

```markdown
**Topic:**  
**Difficulty:** Easy / Medium / Hard  
**Question:**  
**My Answer (from Employee Directory):**  
**Follow-up questions I expect:**  
```
