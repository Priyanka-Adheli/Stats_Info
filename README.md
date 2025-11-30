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
