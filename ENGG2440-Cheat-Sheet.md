# ENGG 2440: Discrete Mathematics - Exam Cheat Sheet

---

## **1. COUNTING PRINCIPLES**

### **Multiplication Principle**
If an action can be broken into sequential steps with $p_1, p_2, \ldots, p_N$ choices respectively:
$$|S| = p_1 \times p_2 \times \cdots \times p_N$$

### **Addition Principle**
If sets $S_1, \ldots, S_m$ form a partition (non-overlapping union):
$$|S| = |S_1| + |S_2| + \cdots + |S_m|$$

### **Subtraction Principle (Complement)**
$$|A| = |S| - |\overline{A}|$$

### **Permutations & Combinations**
- **r-Permutations:** $P(n,r) = \frac{n!}{(n-r)!}$ (ordered)
- **r-Combinations:** $\binom{n}{r} = \frac{n!}{r!(n-r)!}$ (unordered)
- **Generalized binomial coeff:** $\binom{a}{b} = 0$ if $b < 0$ or $b > a$

---

## **2. BINOMIAL & MULTINOMIAL IDENTITIES**

### **Pascal's Identity**
$$\binom{n}{r} = \binom{n-1}{r} + \binom{n-1}{r-1}$$

### **Binomial Theorem**
$$(x+y)^n = \sum_{k=0}^{n} \binom{n}{k} x^k y^{n-k}$$

### **Useful Special Cases**
- Set $x=y=1$: $\sum_{k=0}^{n} \binom{n}{k} = 2^n$
- $\binom{n}{r} = \binom{n}{n-r}$ (symmetry)

### **Multinomial Theorem**
$$(x_1 + x_2 + \cdots + x_k)^n = \sum_{n_1+\cdots+n_k=n} \frac{n!}{n_1! \cdots n_k!} x_1^{n_1} \cdots x_k^{n_k}$$

---

## **3. MATHEMATICAL INDUCTION**

### **Weak Induction (Base Case: $n = k$)**
1. **Base Case:** Prove $P(k)$ is true
2. **Inductive Step:** Assume $P(n)$ true, prove $P(n+1)$ true
3. **Conclusion:** $P(n)$ is true for all $n \geq k$

### **Strong Induction**
1. **Base Case:** Prove $P(k_1), \ldots, P(k_m)$ are true
2. **Inductive Step:** Assume $P(1), \ldots, P(n)$ true, prove $P(n+1)$ true
3. **Conclusion:** $P(n)$ is true for all $n \geq k_1$

**⚠️ Common Error:** Inductive step must work for ALL values, not just $n \geq \text{some value}$

---

## **4. SUMMATIONS**

### **Standard Formulas**
- $\sum_{k=1}^{n} k = \frac{n(n+1)}{2}$
- $\sum_{k=1}^{n} k^2 = \frac{n(n+1)(2n+1)}{6}$
- $\sum_{k=1}^{n} k^3 = \frac{n^2(n+1)^2}{4}$
- $\sum_{k=0}^{n} x^k = \frac{x^{n+1}-1}{x-1}$ (geometric, $x \neq 1$)

### **Summation Laws**
- **Distributive:** $\sum_{k} c \cdot a_k = c \sum_{k} a_k$
- **Associative:** $\sum_{k} (a_k + b_k) = \sum_{k} a_k + \sum_{k} b_k$
- **Telescoping:** $\sum_{k=1}^{n} (a_k - a_{k-1}) = a_n - a_0$

### **Multiple Summation Exchange**
$$\sum_{j=1}^{m} \sum_{k=1}^{n} a_{jk} = \sum_{k=1}^{n} \sum_{j=1}^{m} a_{jk}$$

For $\sum_{j=1}^{n} \sum_{k=j}^{n} a_{jk} = \sum_{k=1}^{n} \sum_{j=1}^{k} a_{jk}$

---

## **5. ASYMPTOTICS**

### **Big-O Notation** ($f(x) = O(g(x))$)
$$\exists c > 0, x_0 \geq 0: \quad |f(x)| \leq c \cdot g(x) \quad \forall x \geq x_0$$
(Upper bound - "grows at most like")

### **Big-Omega Notation** ($f(x) = \Omega(g(x))$)
$$\exists c > 0, x_0 \geq 0: \quad |f(x)| \geq c \cdot g(x) \quad \forall x \geq x_0$$
(Lower bound - "grows at least like")

### **Small-o Notation** ($f(x) = o(g(x))$)
$$\lim_{x\to\infty} \frac{f(x)}{g(x)} = 0$$
(Strict upper bound - "grows strictly slower than")

### **Small-omega Notation** ($f(x) = \omega(g(x))$)
$$\lim_{x\to\infty} \frac{g(x)}{f(x)} = 0$$
(Strict lower bound - "grows strictly faster than")

### **Big-Theta Notation** ($f(x) = \Theta(g(x))$)
$$f(x) = O(g(x)) \land f(x) = \Omega(g(x))$$
(Tight bound - "grows like")

### **Properties**
- **Transitivity:** $P(f) = P(g) \wedge P(g) = P(h) \Rightarrow P(f) = P(h)$ ($P$ = O, o, $\Omega$, $\omega$, $\Theta$)
- **Sum Rule:** $f + g = O(\max\{f, g\})$
- **Product Rule:** If $f_1 = O(g_1)$ and $f_2 = O(g_2)$, then $f_1 \cdot f_2 = O(g_1 \cdot g_2)$

---

## **6. RECURRENCE RELATIONS**

### **Characteristic Equation Method** (Homogeneous)
For $T(n) = a_1 T(n-1) + a_2 T(n-2) + \cdots + a_d T(n-d)$:

1. Assume $T(n) = r^n$, solve characteristic equation: $r^d = a_1 r^{d-1} + \cdots + a_d$
2. If roots $r_1, \ldots, r_d$ are distinct: $T(n) = c_1 r_1^n + \cdots + c_d r_d^n$
3. Use initial conditions to find constants

### **Inhomogeneous Recurrence**
$$T(n) = T_h(n) + T_p(n)$$
where $T_h$ solves homogeneous part, $T_p$ is particular solution

### **Finding Particular Solution** (if $F(n) = p(n) s^n$)
- If $s$ **not** a root: try $T_p(n) = q(n) s^n$ (degree of $q$ = degree of $p$)
- If $s$ **is** a root with multiplicity $m$: try $T_p(n) = n^m q(n) s^n$

### **Common Examples**
- **Tower of Hanoi:** $T(n) = 2T(n-1) + 1 \Rightarrow T(n) = 2^n - 1$

---

## **7. PROBABILITY**

### **Basic Definitions**
**Sample Space & Probability Function:**
- $S$ = set of all outcomes
- $p(s) \geq 0$ for each $s \in S$
- $\sum_{s \in S} p(s) = 1$

**Event:** $T \subseteq S$, with $P(T) = \sum_{s \in T} p(s)$

### **Equally Likely Outcomes**
If all outcomes equally likely: $p(s) = \frac{1}{|S|}$, then $P(T) = \frac{|T|}{|S|}$

### **Binomial Distribution**
$$P(\text{exactly } k \text{ heads in } n \text{ flips}) = \binom{n}{k} p^k (1-p)^{n-k}$$

### **Complement Rule**
$$P(\overline{E}) = 1 - P(E)$$

### **Conditional Probability**
$$P(E|F) = \frac{P(E \cap F)}{P(F)}$$

---

## **8. GRAPH THEORY**

### **Definitions**
- **Simple Graph:** No loops, no multiple edges between vertices
- **Degree:** $\deg(v)$ = number of incident edges (loop counts twice)
- **Handshaking Lemma:** $\sum_{v \in V} \deg(v) = 2|E|$
- **Corollary:** Every graph has even number of odd-degree vertices

### **Graph Properties**
- **Path:** Sequence of distinct vertices $v_0 - v_1 - \cdots - v_k$
- **Cycle:** Path where $v_0 = v_k$ (length $\geq 3$)
- **Connected:** Path exists between every pair of vertices
- **Acyclic:** No cycles
- **Tree:** Connected and acyclic; has $|V|-1$ edges

### **Dijkstra's Algorithm** (Shortest Path)
```
1. Initialize: c(start) = 0, c(v) = ∞ for all other v
2. While unvisited vertices remain:
   - Pick vertex v* with smallest c(v*)
   - Mark v* as visited
   - For each neighbor u of v*:
     c(u) ← min{c(u), c(v*) + w(v*,u)}
```

### **Minimum Spanning Tree (MST)**
- Tree connecting all vertices with minimum total weight
- **Kruskal's:** Greedily add smallest edges avoiding cycles
- **Prim's:** Build from single vertex, always add smallest edge to new vertex

### **Number of Cycles**
In a grid/ladder graph, count cycles by identifying "vertical edges" (bridges between layers)

---

## **9. QUICK REFERENCE: Proof Techniques**

| Technique | When to Use | How |
|-----------|------------|-----|
| **Direct Proof** | Statement P → Q | Assume P, derive Q |
| **Contrapositive** | Prove ¬Q → ¬P | Often easier than P → Q |
| **Contradiction** | Assume ¬P leads to ⊥ | Useful for "no alternative" claims |
| **Cases** | Multiple scenarios | Partition into exhaustive cases |
| **Induction** | All integers $n \geq k$ | Base + inductive step |
| **Combinatorial** | Two ways count same thing | Interpret algebraic identity as counting |

---

## **10. COMMON MISTAKES TO AVOID**

1. ❌ Confusing permutations (ordered) with combinations (unordered)
2. ❌ Forgetting base case in induction, or inductive step fails for small $n$
3. ❌ In asymptotics: mixing definitions (e.g., $O$ vs $o$)
4. ❌ Double-counting in inclusion-exclusion
5. ❌ Not checking if $s$ is a root of characteristic equation when finding particular solution
6. ❌ Misapplying Dijkstra's to graphs with negative weights
7. ❌ Confusing expected value formula ($E[X] = \sum x \cdot P(X=x)$)
8. ❌ In probability: forgetting to normalize (ensure sum = 1)

---

## **11. FORMULA SUMMARY**

| Concept | Formula |
|---------|---------|
| Factorial | $n! = 1 \times 2 \times \cdots \times n$ |
| Permutation | $P(n,r) = \frac{n!}{(n-r)!}$ |
| Combination | $\binom{n}{r} = \frac{n!}{r!(n-r)!}$ |
| Sum of first $n$ integers | $1 + 2 + \cdots + n = \frac{n(n+1)}{2}$ |
| Sum of first $n$ squares | $1^2 + \cdots + n^2 = \frac{n(n+1)(2n+1)}{6}$ |
| Geometric sum | $\sum_{k=0}^{n} r^k = \frac{r^{n+1}-1}{r-1}$ |
| Fibonacci (approx) | $F_n \approx \frac{\phi^n}{\sqrt{5}}$ where $\phi = \frac{1+\sqrt{5}}{2}$ |
| Binomial coeff sum | $\sum_{k=0}^{n} \binom{n}{k} = 2^n$ |

---

**Tips for Exam:**
- ✅ Show ALL work and justify steps
- ✅ State which counting principle/theorem you're using
- ✅ For induction: explicitly state base case and inductive hypothesis
- ✅ For asymptotics: provide constants $c$ and $x_0$ explicitly
- ✅ For graph problems: draw the graph if not provided
- ✅ Check your answer makes sense (e.g., probability ≤ 1)
