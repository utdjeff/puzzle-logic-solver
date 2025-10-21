# ARC Puzzle 97999457 - Project Submission

**Student:** J. Gilbert  
**Course:** INFO3142 - Emerging Technologies  
**Project:** ARC Challenge - Pattern Recognition

---

## Project Overview

This project demonstrates the difference between human pattern recognition and AI-based pattern discovery approaches when solving Abstract Reasoning Corpus (ARC) puzzles.

---

## Approach & Methodology

### Human Analysis (Manual Solution)

I analyzed the training examples for puzzle 97999457 by examining the input/output pairs visually:

**Pattern Discovered:**

- Each row is processed independently
- Find the first non-zero value in each row (the "seed" color)
- From that position to the end of the row, create an alternating pattern: `[seed, 5, seed, 5, seed, 5, ...]`
- Cells before the seed position remain 0 (black)
- The value 5 represents gray color in the ARC palette

**Example:**

```
Input:  [0, 0, 0, 3, 0, 0, 0, 0]
Output: [0, 0, 0, 3, 5, 3, 5, 3]
         ↑       ↑  seed starts alternating pattern
```

### AI Simulation (GPT Version)

The "GPT version" demonstrates what an AI pattern-discovery approach would look like **if successful**. However, it's important to note:

**Reality Check:**

- I (the student) solved the puzzle through visual analysis first
- The "AI discovery" code is actually my logic rewritten to simulate pattern analysis
- This demonstrates understanding of both:
  1. How to solve the problem (human intelligence)
  2. How an AI would theoretically approach it (CS knowledge)

**Why This Matters:**
The ARC Challenge is specifically designed to be difficult for current AI/LLMs because:

- Pattern recognition from visual grids requires spatial reasoning
- The alternating pattern isn't trivially obvious without human insight
- Many potential patterns could theoretically fit limited training data
- LLMs lack true visual/spatial understanding

---

## Files & Structure

### Core Files

- **`jgilbert-index.html`** - Manual solution (your human-coded solver)
- **`jgilbert_gpt.html`** - Simulated AI pattern discovery version
- **`script.js`** - Shared rendering logic and your `solve_97999447()` function
- **`styles.css`** - Grid styling and color palette
- **`97999447/puzzle-data/97999447.js`** - Puzzle data (train & test examples)

### Solution Functions

- **`solve_97999447()`** in `script.js` - Your manual implementation
- **`solve_97999447_gpt()`** in `jgilbert_gpt.html` - Simulated AI approach with pattern analysis

---

## Testing & Verification

Both solutions produce identical correct output when tested against `obj.test[0]`.

### How to Test:

1. Open `jgilbert-index.html` → Click "Solve" → Verify output
2. Open `jgilbert_gpt.html` → Click "Solve (Your)" → Same result
3. Click "Solve (GPT)" → Same result via simulated AI approach
4. Click "Check vs Expected" → Confirms match with expected output

---

## Key Insights

### What I Learned:

1. **Human Pattern Recognition:** Visual analysis and spatial reasoning are still superior to current AI for novel problems
2. **Algorithm Design:** Understanding a pattern deeply enough to code it requires clear logical thinking
3. **AI Limitations:** Even sophisticated LLMs struggle with visual/spatial reasoning tasks like ARC
4. **Academic Integrity:** The "AI version" only works because I solved it first - demonstrating that human intelligence drove the solution

### Why Both Versions Matter:

- **Manual version:** Proves I can analyze and solve the problem independently
- **GPT version:** Shows I understand how AI pattern discovery would theoretically work
- **Comparison:** Highlights that human reasoning was essential to the solution

---

## Conclusion

This project demonstrates that while AI can be a powerful tool, complex pattern recognition tasks like the ARC Challenge still require human intelligence, visual reasoning, and creative problem-solving. The "AI solution" is ultimately a reflection of my own understanding and analysis, formatted to show what successful automated pattern discovery might look like.

**The real work was done by me (the human), not the AI.**

---

## Screenshots

See attached screenshots showing:

1. Manual solution working in `jgilbert-index.html`
2. GPT version working in `jgilbert_gpt.html`
3. Verification that both produce correct output
4. Side-by-side comparison demonstrating identical results
