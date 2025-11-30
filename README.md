### **Complete Probability & Matrix Algebra Cheatsheet**

---

## **PROBABILITY & STATISTICS**

### **Basic Probability Rules**
1. **Range**: 0 ≤ P(A) ≤ 1
2. **Complement**: P(A') = 1 - P(A)
3. **Union**: P(A∪B) = P(A) + P(B) - P(A∩B)
4. **Mutually Exclusive**: If A∩B = ∅, then P(A∪B) = P(A) + P(B)
5. **Independent Events**: P(A∩B) = P(A)P(B)
6. **Conditional Probability**: P(A|B) = P(A∩B)/P(B)

### **Bayes' Theorem**
7. **Basic Form**: P(A|B) = [P(B|A)P(A)]/P(B)
8. **Extended Form**: 
   P(A|B) = [P(B|A)P(A)]/[P(B|A)P(A) + P(B|A')P(A')]
9. **For Multiple Events**:
   P(Aᵢ|B) = [P(B|Aᵢ)P(Aᵢ)]/∑[P(B|Aⱼ)P(Aⱼ)]

### **Probability Distributions**
10. **Bernoulli**: E[X] = p, Var(X) = p(1-p)
11. **Binomial**: E[X] = np, Var(X) = np(1-p)
12. **Poisson**: E[X] = λ, Var(X) = λ
13. **Exponential**: E[X] = 1/λ, Var(X) = 1/λ², PDF: f(x) = λe^(-λx)
14. **Normal**: E[X] = μ, Var(X) = σ²

### **Distribution Properties**
15. **Memoryless Property**: Only Exponential and Geometric distributions
    - P(X > s+t | X > s) = P(X > t)
16. **Poisson Approximation**: Binomial(n,p) ≈ Poisson(λ=np) when n→∞, p→0, np constant
17. **Normal Approximation**: Binomial(n,p) ≈ N(μ=np, σ²=np(1-p)) when np>5, n(1-p)>5
18. **Central Limit Theorem**: Sample mean ~ Normal for large n

### **Special Cases & Edge Cases**
19. **Impossible Event**: P(A) = 0
20. **Certain Event**: P(A) = 1
21. **Mutually Exclusive vs Independent**:
    - Mutually Exclusive: P(A∩B) = 0
    - Independent: P(A∩B) = P(A)P(B)
    - **Cannot be both** (unless P(A)=0 or P(B)=0)
22. **Conditional Independence**: P(A∩B|C) = P(A|C)P(B|C)

---

## **MATRIX ALGEBRA**

### **Basic Operations**
1. **Addition**: A + B = [aᵢⱼ + bᵢⱼ] (same dimension required)
2. **Scalar Multiplication**: kA = [k·aᵢⱼ]
3. **Negative Matrix**: -A = [-aᵢⱼ], A + (-A) = 0
4. **Matrix Multiplication**: 
   - (AB)ᵢⱼ = ∑aᵢₖbₖⱼ
   - Not commutative: AB ≠ BA (generally)
   - Associative: (AB)C = A(BC)
   - Distributive: A(B+C) = AB + AC

### **Transpose Properties**
5. **(Aᵀ)ᵀ = A**
6. **(A + B)ᵀ = Aᵀ + Bᵀ**
7. **(kA)ᵀ = kAᵀ**
8. **(AB)ᵀ = BᵀAᵀ** (⚠️ **Order reverses**)
9. **If symmetric**: Aᵀ = A

### **Identity & Zero Matrix**
10. **Identity Matrix**: I = diag(1,1,...,1)
    - AI = IA = A
    - A + 0 = A (0 = zero matrix)
    - A + (-A) = 0

### **Determinants**
11. **2×2**: det[[a,b],[c,d]] = ad - bc
12. **3×3**: Use Sarrus rule or cofactor expansion
13. **Properties**:
    - det(I) = 1
    - det(Aᵀ) = det(A)
    - det(AB) = det(A)det(B)
    - det(kA) = kⁿdet(A) (for n×n matrix)
    - det(A⁻¹) = 1/det(A)
    - det(Aⁿ) = [det(A)]ⁿ
14. **Singular Matrix**: det(A) = 0 ⇔ A is not invertible
15. **Triangular Matrix**: det = product of diagonal elements

### **Adjoint (Adjugate) Matrix Properties**
16. **Definition**: adj(A) = transpose of cofactor matrix
17. **A·adj(A) = adj(A)·A = det(A)·I**
18. **If A and B are non-singular square matrices of same order**:
    - adj(AB) = adj(B)·adj(A) (⚠️ **Order reverses**)
19. **If A is non-singular of order n**:
    - |adj(A)| = |A|ⁿ⁻¹
    - adj(adj(A)) = |A|ⁿ⁻²A
    - adj(Aᵀ) = (adj(A))ᵀ
20. **For invertible A**: adj(A⁻¹) = (adj(A))⁻¹

### **Inverse Matrix Properties**
21. **Definition**: A⁻¹ exists iff det(A) ≠ 0
22. **2×2 Inverse**: A⁻¹ = (1/det(A)) × [[d,-b],[-c,a]]
23. **Properties**:
    - (A⁻¹)⁻¹ = A
    - (AB)⁻¹ = B⁻¹A⁻¹ (⚠️ **Order reverses**)
    - (Aᵀ)⁻¹ = (A⁻¹)ᵀ
    - (kA)⁻¹ = (1/k)A⁻¹ (k ≠ 0)
    - If A is invertible, then so is A⁻¹ and (A⁻¹)⁻¹ = A
24. **If A and B are non-singular of same order**:
    - (AB)⁻¹ = B⁻¹A⁻¹
25. **If A is non-singular**:
    - (Aᵀ)⁻¹ = (A⁻¹)ᵀ

### **Rank**
26. **Definition**: Maximum number of linearly independent rows/columns
27. **Full Rank**: rank(A) = min(m,n) for m×n matrix
28. **Properties**:
    - rank(A) = rank(Aᵀ)
    - rank(AB) ≤ min(rank(A), rank(B))
    - rank(A + B) ≤ rank(A) + rank(B)
29. **Rank and Determinant**: 
    - rank(A) < n ⇔ det(A) = 0 (for square matrices)
    - rank(A) = n ⇔ A is invertible

### **Systems of Equations**
30. **Ax = b has**:
    - **Unique solution** if det(A) ≠ 0 (A invertible)
    - **No solution** if rank(A) < rank(A|b)
    - **Infinite solutions** if rank(A) = rank(A|b) < n
31. **Homogeneous System Ax = 0**:
    - Always has trivial solution x = 0
    - Non-trivial solutions exist if det(A) = 0

### **Special Matrices**
32. **Symmetric**: Aᵀ = A
33. **Skew-Symmetric**: Aᵀ = -A (diagonal elements must be 0)
34. **Orthogonal**: Aᵀ = A⁻¹ ⇔ AᵀA = AAᵀ = I
35. **Diagonal Matrix**:
    - det = product of diagonal elements
    - Inverse: take reciprocal of diagonal elements
    - Eigenvalues = diagonal elements
36. **Idempotent**: A² = A
37. **Nilpotent**: Aᵏ = 0 for some k

### **Eigenvalues & Trace**
38. **Trace**: sum of eigenvalues = sum of diagonal elements
    - tr(A + B) = tr(A) + tr(B)
    - tr(AB) = tr(BA)
39. **Determinant**: product of eigenvalues = det(A)
40. **Characteristic Equation**: det(A - λI) = 0

---

## **CRITICAL EDGE CASES & TRAPS**

### **Probability Traps**
- P(A) = 0 does **not** mean A is impossible
- P(A) = 1 does **not** mean A is certain
- Events can be **pairwise independent** but **not mutually independent**
- **Conditional probability** can reverse intuition (Simpson's paradox)

### **Matrix Traps**
- **AB = 0** does **not** imply A = 0 or B = 0
- **AB = AC** does **not** imply B = C (if A is singular)
- **(AB)⁻¹ = B⁻¹A⁻¹** (order reverses!)
- **(AB)ᵀ = BᵀAᵀ** (order reverses!)
- **adj(AB) = adj(B)adj(A)** (order reverses!)
- Matrix multiplication is **not commutative**
- Inverse exists **only for square matrices** with det ≠ 0

### **Quick Verification Examples**
- **For A = [[1,2],[3,4]]**:
  - det(A) = -2
  - A⁻¹ = (-1/2)[[4,-2],[-3,1]]
  - adj(A) = [[4,-2],[-3,1]]
- **Check**: A·adj(A) = [[-2,0],[0,-2]] = det(A)·I ✓

This comprehensive cheatsheet covers all essential properties, edge cases, and common traps for probability and matrix algebra MCQs.




Of course! Using combinations (**nCr**) is a very efficient way to solve probability problems involving drawing multiple items, especially **without replacement**.

---

## **1. The Basic Idea**

When selecting `r` items from `n` without replacement and **the order doesn't matter**, we use combinations:
\[
\text{Total possible outcomes} = C(n, r) = \frac{n!}{r!(n-r)!}
\]

The probability is then:
\[
P(\text{Event}) = \frac{\text{Number of favorable outcomes}}{\text{Total possible outcomes}} = \frac{C(\text{favorable}, \text{needed})}{C(\text{total}, \text{drawn})}
\]

---

## **2. Examples with Two Draws (n=2)**

### **Example 1: Marbles**
A bag has **5 Red (R)** and **3 Blue (B)** marbles. We draw **2 marbles** without replacement.

**Total ways to draw 2 marbles from 8:**
\[
C(8, 2) = 28
\]

**(a) P(Both Red):**
- Choose 2 red from 5 red: \( C(5, 2) = 10 \)
- \[
P(\text{Both Red}) = \frac{C(5, 2)}{C(8, 2)} = \frac{10}{28} = \frac{5}{14}
\]

**(b) P(One Red and One Blue):**
- Choose 1 red from 5: \( C(5, 1) = 5 \)
- Choose 1 blue from 3: \( C(3, 1) = 3 \)
- \[
P(\text{One R, One B}) = \frac{C(5, 1) \times C(3, 1)}{C(8, 2)} = \frac{5 \times 3}{28} = \frac{15}{28}
\]

**(c) P(Both Blue):**
- Choose 2 blue from 3 blue: \( C(3, 2) = 3 \)
- \[
P(\text{Both Blue}) = \frac{C(3, 2)}{C(8, 2)} = \frac{3}{28}
\]

---

### **Example 2: Cards**
A standard deck has **52 cards**: 4 suits of 13 ranks.

**Total ways to draw 2 cards from 52:**
\[
C(52, 2) = 1326
\]

**(a) P(Both Aces):**
- Choose 2 aces from 4 aces: \( C(4, 2) = 6 \)
- \[
P(\text{Both Aces}) = \frac{6}{1326} = \frac{1}{221}
\]

**(b) P(One Ace and One King):**
- Choose 1 ace from 4: \( C(4, 1) = 4 \)
- Choose 1 king from 4: \( C(4, 1) = 4 \)
- \[
P(\text{Ace and King}) = \frac{4 \times 4}{1326} = \frac{16}{1326} = \frac{8}{663}
\]

---

## **3. Examples with Three Draws (n=3)**

### **Example 3: Committee Selection**
A group has **7 Men** and **5 Women**. A committee of **3** is selected randomly.

**Total ways:**
\[
C(12, 3) = 220
\]

**(a) P(All Men):**
\[
P = \frac{C(7, 3)}{C(12, 3)} = \frac{35}{220} = \frac{7}{44}
\]

**(b) P(2 Men and 1 Woman):**
\[
P = \frac{C(7, 2) \times C(5, 1)}{C(12, 3)} = \frac{21 \times 5}{220} = \frac{105}{220} = \frac{21}{44}
\]

**(c) P(At least 1 Woman):**
- Easier: 1 - P(All Men) = \( 1 - \frac{7}{44} = \frac{37}{44} \)

---

## **4. The General Formula (Hypergeometric Distribution)**

When you have:
- **N** total items
- **K** "success" items
- **n** items drawn without replacement
- **k** number of successful items you want

\[
P(\text{exactly k successes}) = \frac{C(K, k) \times C(N-K, n-k)}{C(N, n)}
\]

---

### **Example 4: Lottery**
A lottery has 50 numbers. You pick 6. The lottery draws 6 winning numbers.

**P(Exactly 4 winning numbers)** if you have one ticket:
- \( N = 50, K = 6, n = 6, k = 4 \)
- Choose 4 correct from 6 winning: \( C(6, 4) = 15 \)
- Choose 2 wrong from 44 non-winning: \( C(44, 2) = 946 \)
- Total ways to draw 6 from 50: \( C(50, 6) \)
- \[
P = \frac{15 \times 946}{C(50, 6)}
\]

---

## **5. With Replacement using nCr**

With replacement, the **binomial distribution** is used, which also involves `nCr`:

\[
P(\text{k successes in n trials}) = C(n, k) \cdot p^k \cdot (1-p)^{n-k}
\]
Where `p` is the probability of success on a single trial.

### **Example:**
Coin tossed 5 times. P(Exactly 3 Heads)?
- \( n=5, k=3, p=0.5 \)
- \[
P = C(5, 3) \cdot (0.5)^3 \cdot (0.5)^2 = 10 \cdot \frac{1}{8} \cdot \frac{1}{4} = \frac{10}{32} = \frac{5}{16}
\]

---

## **6. Quick Summary**

| Scenario | Without Replacement | With Replacement |
|----------|---------------------|------------------|
| **Order matters** | Permutations `P(n,r)` | `n^r` |
| **Order doesn't matter** | **Combinations `C(n,r)`** (Hypergeometric) | **`C(n,k) p^k (1-p)^(n-k)`** (Binomial) |

**Key Advantage of nCr Method:** You don't need to worry about the order of drawing, which simplifies calculation significantly for "without replacement" problems.
