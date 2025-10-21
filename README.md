# 🧩 Puzzle Logic Solver (Human vs AI)

This project demonstrates my interest in combining **human reasoning** with **algorithmic problem-solving**.  
I manually analyzed a visual puzzle, translated that logic into code, and compared the output against an **AI-generated solution** to study differences in reasoning and efficiency.

---

## ⚙️ Tech Stack
- HTML  
- CSS  
- JavaScript  
- JSON (data parsing)

---

## 🧠 Key Features
- Converts structured puzzle data from **JSON** files into **JavaScript objects** for processing.  
- Implements logic-based solving inspired by human reasoning patterns.  
- Compares **human logic vs AI-generated algorithms** for performance and accuracy.  
- Dynamic DOM updates for real-time puzzle feedback.  

---

## 📂 Example Data
```json
{
  "puzzle": "Sample 3x3 Grid",
  "grid": [
    [1, 0, 1],
    [0, 1, 0],
    [1, 1, 0]
  ],
  "rule": "Each row must contain exactly two 1s"
}
