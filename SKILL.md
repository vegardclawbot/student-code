---
name: student-code
description: Generate readable, pedagogical Python code for Norwegian high school physics students (ages 16-19). Use when creating code examples FOR STUDENTS or when user explicitly requests "readable" or "for students" code. Prioritizes understanding over efficiency with Norwegian variable names, step-by-step logic, and clear comments. Core principle - "Målet er ikke å ha en effektiv kode, men en lesbar kode" (The goal is not to have efficient code, but readable code).
---

# student-code

Generate Python code that Norwegian high school students (ages 16-19) can read and understand.

## Core Principle

**"Målet er ikke å ha en effektiv kode, men en lesbar kode"**  
*"The goal is not to have efficient code, but readable code"*

## When to Use This Skill

Use this skill when:
- Generating code FOR STUDENTS (not for Vegard's own use)
- User mentions "for students", "readable", "simple"
- Creating teaching materials or examples
- Physics or math calculations for educational purposes

Do NOT use when:
- Code is for Vegard himself (can use advanced features)
- Production code or performance-critical applications
- User explicitly requests "efficient" or "optimized" code

## The Non-Negotiable Rules

### 1. Norwegian Variable Names (ALWAYS)
```python
# ✓ CORRECT
hastighet = 10  # m/s
posisjon = 50  # m
tid = 5  # s

# ✗ WRONG
v = 10  # Too cryptic
speed = 10  # English
```

See [norwegian-physics-terms.md](references/norwegian-physics-terms.md) for common terms.

### 2. Step-by-Step, Transparent Logic
```python
# ✓ CORRECT - Clear steps
starthastighet = 0  # m/s
akselerasjon = 9.81  # m/s²
tid = 5  # s
hastighet = starthastighet + akselerasjon * tid

# ✗ WRONG - Too compact
v = 0 + 9.81 * 5
```

### 3. Comments Explain WHY (Not Just What)
```python
# ✓ CORRECT
# Beregn kraft med Newtons 2. lov: F = m * a
kraft = masse * akselerasjon

# ✗ WRONG - Redundant
# Sett kraft til masse ganger akselerasjon
kraft = masse * akselerasjon
```

### 4. Structure Like Blackboard Math

Code should mirror how students solve on a blackboard:

```python
# 1. Gitt informasjon
masse = 50  # kg
akselerasjon = 2  # m/s²

# 2. Beregn kraft (F = m * a)
kraft = masse * akselerasjon

# 3. Resultat
print(f"Kraft: {kraft} N")
```

### 5. Avoid "Clever" Solutions

**Never use** (initially):
- List comprehensions: `[x*2 for x in range(10)]`
- Lambda functions: `lambda x: x**2`
- Ternary operators: `x if y else z`
- Multiple assignment: `a, b = 1, 2`
- Chained operations without explanation

### 6. Use `while` Before `for` (Usually)

Students learn while-loops first:

```python
# ✓ PREFERRED (early in curriculum)
tid = 0
while tid <= 10:
    print(f"Tid: {tid}s")
    tid = tid + 1

# Use for-loops only after while is mastered
for tid in [0, 1, 2, 3, 4, 5]:
    print(f"Tid: {tid}s")
```

## Code Generation Workflow

### Step 1: Identify What Student Has Learned

Before generating code, ask yourself:
- Have students learned lists yet?
- Have students learned functions?
- Are they comfortable with while-loops?

**If unsure**, default to the simplest approach (variables + while-loops).

### Step 2: Structure the Solution

Every code example should have:

1. **Setup section** - Given information with units
2. **Calculation section** - Apply formula with comment
3. **Output section** - Display result

```python
# 1. Gitt informasjon
<variables>

# 2. Beregn <quantity>
<calculation>

# 3. Resultat
<output>
```

### Step 3: Add Meaningful Comments

- State the physics/math concept: `# Newtons 2. lov: F = m * a`
- Explain non-obvious steps
- Include units: `masse = 10  # kg`

### Step 4: Verify Readability

Ask:
- Can a 16-year-old follow this line-by-line?
- Does it look like something they'd write on paper?
- Are variable names in Norwegian?
- No advanced Python features?

## Common Patterns

### Simple Calculation
```python
# Gitt informasjon
masse = 10  # kg
akselerasjon = 5  # m/s²

# Beregn kraft (F = m * a)
kraft = masse * akselerasjon

# Skriv ut resultatet
print(f"Kraft: {kraft} N")
```

### Repeated Calculation (while-loop)
```python
# Startbetingelser
v0 = 0  # m/s
a = 9.81  # m/s²

# Beregn hastighet for hvert tidspunkt
tid = 0
while tid <= 10:
    hastighet = v0 + a * tid
    print(f"Tid {tid}s: hastighet = {hastighet:.2f} m/s")
    tid = tid + 1
```

### Building a List
```python
# Startbetingelser
v0 = 0
a = 9.81

# Lag en liste for å lagre resultatene
hastighet_liste = []

# Beregn og lagre hastighet for hvert tidspunkt
tid = 0
while tid <= 10:
    hastighet = v0 + a * tid
    hastighet_liste.append(hastighet)
    tid = tid + 1

# Skriv ut alle resultatene
for v in hastighet_liste:
    print(f"Hastighet: {v:.2f} m/s")
```

## Progressive Complexity

Match code complexity to curriculum stage:

**Week 1-2:** Variables, arithmetic, print
**Week 3-4:** If-statements
**Week 5-6:** While-loops
**Week 7-8:** Lists + for-loops
**Week 9-10:** Functions
**Week 11+:** Libraries (matplotlib, numpy)

Don't introduce concepts before students have learned them.

## References

- [norwegian-physics-terms.md](references/norwegian-physics-terms.md) - Physics vocabulary English → Norwegian
- [code-style-guide.md](references/code-style-guide.md) - Complete style rules and examples

## Examples

### Example 1: Position from Velocity
**Request:** "Code to calculate position given velocity and time"

**Output:**
```python
# Gitt informasjon
hastighet = 10  # m/s
tid = 5  # s

# Beregn posisjon
posisjon = hastighet * tid

# Skriv ut resultatet
print(f"Posisjon: {posisjon} m")
```

### Example 2: Force from Mass and Acceleration
**Request:** "Calculate force from mass and acceleration for students"

**Output:**
```python
# Gitt informasjon
masse = 50  # kg
akselerasjon = 2  # m/s²

# Beregn kraft med Newtons 2. lov (F = m * a)
kraft = masse * akselerasjon

# Skriv ut resultatet
print(f"Kraft: {kraft} N")
```

### Example 3: Velocity Over Time
**Request:** "Show how velocity changes with constant acceleration"

**Output:**
```python
# Startbetingelser
v0 = 0  # m/s (starthastighet)
a = 9.81  # m/s² (tyngdeakselerasjon)

# Beregn hastighet for hvert sekund
tid = 0
while tid <= 10:
    # Bruk formelen v = v0 + a*t
    hastighet = v0 + a * tid
    print(f"Tid {tid}s: hastighet = {hastighet:.2f} m/s")
    tid = tid + 1
```

## Remember

Every line of code is a teaching opportunity. If a student can't understand it by reading it, simplify until they can.

*"The code IS the teaching. It must teach by being readable."*
