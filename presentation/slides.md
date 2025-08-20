---
marp: true
theme: default
paginate: true
math: mathjax
header: 'Algorithm Analysis & Complexity'
footer: 'Contact: 21f1000737@ds.study.iitm.ac.in'
style: |
  .custom-title {
    color: #2c3e50;
    text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
  }
  .highlight-box {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 20px;
    border-radius: 15px;
    margin: 20px 0;
  }
  .equation-box {
    background: #f8f9fa;
    border-left: 5px solid #007bff;
    padding: 15px;
    margin: 10px 0;
    font-family: 'Courier New', monospace;
  }
---

<!-- _class: custom-title -->
# Algorithm Analysis & Complexity
## Understanding Big O Notation

**IIT Madras Data Science Program**
*Created with Marp*

---

<!-- _paginate: false -->
<!-- _header: "" -->
<!-- _footer: "" -->
<!-- _class: invert -->

![bg](https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2340&q=80)

# <!-- fit --> Algorithmic Complexity
## The Heart of Computer Science

---

# Time Complexity Analysis
## Common Algorithmic Patterns

<div class="highlight-box">

**Key Complexity Classes:**
- **O(1)** - Constant time
- **O(log n)** - Logarithmic time  
- **O(n)** - Linear time
- **O(n log n)** - Linearithmic time
- **O(n²)** - Quadratic time

</div>

---

# Mathematical Foundations
## Big O Notation

<div class="equation-box">

**Definition:** f(n) = O(g(n)) if there exist positive constants c and n₀ such that:

$$f(n) \leq c \cdot g(n) \text{ for all } n \geq n_0$$

</div>

**Example:** Bubble Sort Analysis
$$T(n) = \sum_{i=1}^{n-1} \sum_{j=1}^{n-i} c = O(n^2)$$

---

<!-- _backgroundColor: #1a1a2e -->
<!-- _color: #eee -->

# Space vs Time Trade-offs
## Memory Optimization Strategies

![bg right:45%](https://images.unsplash.com/photo-1518186285589-2f7649de83e0?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80)

- **Hash Tables:** O(1) access, O(n) space
- **Binary Trees:** O(log n) operations
- **Dynamic Programming:** Trading space for time efficiency

---

# Practical Examples
## Real-world Algorithm Analysis

<div class="equation-box">

**Merge Sort Recurrence:**
$$T(n) = 2T(n/2) + O(n)$$
$$\text{Solution: } T(n) = O(n \log n)$$

</div>

**Master Theorem Application:**
For recurrence T(n) = aT(n/b) + f(n), compare f(n) with n^(log_b(a))

---

# Thank You!
## Questions & Discussion

<div class="highlight-box">

**Contact Information:**
📧 21f1000737@ds.study.iitm.ac.in
🏫 IIT Madras Data Science Program

</div>

*"The best algorithms are not just fast, they're elegant"*