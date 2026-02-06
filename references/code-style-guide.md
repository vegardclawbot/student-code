# Student Code Style Guide

Style rules for generating readable Python code for Norwegian high school physics students (ages 16-19).

## The Golden Rule

**"Målet er ikke å ha en effektiv kode, men en lesbar kode"**  
*"The goal is not to have efficient code, but readable code"*

## Core Principles

### 1. Norwegian Variable Names (Always)
```python
# ✓ GOOD
hastighet = 10  # m/s
posisjon = 50  # m

# ✗ BAD
v = 10  # unclear
speed = 10  # English
```

### 2. Step-by-Step Explicit Logic
```python
# ✓ GOOD - Transparent
starthastighet = 0
akselerasjon = 9.81
tid = 5
hastighet = starthastighet + akselerasjon * tid

# ✗ BAD - Too clever
v = 0 + 9.81 * 5  # calculation inline, no explanation
```

### 3. Comments Explain WHY
```python
# ✓ GOOD
# Beregn kraft med Newtons 2. lov: F = m * a
kraft = masse * akselerasjon

# ✗ BAD
# Beregn kraft
kraft = masse * akselerasjon  # comment doesn't add value
```

### 4. One Concept at a Time
```python
# ✓ GOOD - One new concept: while-loop
tid = 0
while tid <= 10:
    print(f"Tid: {tid}s")
    tid = tid + 1

# ✗ BAD - Too many concepts at once
[print(f"Tid: {t}s") for t in range(11)]  # list comprehension + range + f-string
```

## When to Use Different Constructs

### Loops

**Use `while` for iteration (initially):**
- Students learn while-loops first
- More explicit about increment
- Clearer for physics (time stepping)

```python
tid = 0
while tid <= 10:
    hastighet = v0 + a * tid
    print(f"Tid: {tid}s, hastighet: {hastighet} m/s")
    tid = tid + 1
```

**Use `for` loops (after while is mastered):**
- When iterating over existing lists
- After students understand iteration concept

```python
tid_liste = [0, 1, 2, 3, 4, 5]
for tid in tid_liste:
    hastighet = v0 + a * tid
    print(f"Hastighet: {hastighet} m/s")
```

**Avoid `range()` initially:**
- Introduces multiple concepts
- Use explicit values or while-loops first

### Data Structures

**Start with simple variables:**
```python
hastighet1 = 10
hastighet2 = 20
hastighet3 = 30
```

**Then introduce lists:**
```python
hastighet_liste = []
hastighet_liste.append(10)
hastighet_liste.append(20)
```

**Avoid dictionary/sets initially:**
- Introduce only after lists are solid

### Functions

**Keep functions simple:**
```python
# ✓ GOOD - Clear purpose, simple logic
def beregn_kraft(masse, akselerasjon):
    # F = m * a
    kraft = masse * akselerasjon
    return kraft
```

**Avoid:**
- Multiple return values initially
- Default parameters (until explained)
- *args/**kwargs (too advanced)

## Formatting Conventions

### Variable Naming
- Use descriptive Norwegian names: `starthastighet` not `v0_i`
- Add units in comments: `masse = 10  # kg`
- Separate words with underscore if needed: `hastighet_liste`

### Spacing
```python
# Use spaces around operators
kraft = masse * akselerasjon  # ✓

# Not cramped
kraft=masse*akselerasjon  # ✗
```

### Comments
- One line explaining setup
- One line explaining calculation (with formula reference)
- One line explaining output

```python
# Gitt informasjon
masse = 50  # kg

# Beregn tyngde (G = m * g)
tyngde = masse * 9.81

# Skriv ut resultatet
print(f"Tyngde: {tyngde} N")
```

## What to Avoid

### ✗ List Comprehensions (Initially)
```python
# Too advanced
hastigheter = [v0 + a*t for t in range(11)]
```

### ✗ Lambda Functions
```python
# Too abstract
kraft = lambda m, a: m * a
```

### ✗ Multiple Assignment
```python
# Confusing
masse, akselerasjon = 10, 9.81
```

### ✗ Ternary Operators
```python
# Not readable
resultat = "positiv" if verdi > 0 else "negativ"
```

### ✗ Chained Operations
```python
# Hard to follow
resultat = (v0 + a * t) ** 2 / (2 * h)
# Split into steps instead
```

## Structure Like Blackboard Math

Code should mirror how you would solve on a blackboard:

**Blackboard approach:**
1. Write given information
2. Write formula
3. Substitute values
4. Calculate
5. Write answer

**Code approach:**
```python
# 1. Gitt informasjon
masse = 10  # kg
akselerasjon = 5  # m/s²

# 2 & 3. Beregn kraft (F = m * a)
kraft = masse * akselerasjon

# 4 & 5. Resultat
print(f"Kraft: {kraft} N")
```

## When Students Have NOT Learned Yet

Track what students have learned. Don't use:
- **Lists** - until after intro to lists lesson
- **For-loops** - until after while-loops are solid
- **Functions** - until after function lesson
- **Import statements** - be explicit about prerequisites

## Progressive Complexity

Start simple, add complexity gradually:

**Week 1:** Variables, arithmetic, print
**Week 3:** If-statements
**Week 5:** While-loops
**Week 7:** Lists + for-loops
**Week 9:** Functions
**Week 11:** Libraries (matplotlib)

Don't introduce concepts before their time in the curriculum.
