# Information Theory I — Tasks 1–10
## Course: 578050 Mediencodierung (Media Coding)
### TU Chemnitz | Information Theory I

---

## Table of Contents

1. [Task 1 — Semiotical Threedimensionality](#task-1)
2. [Task 2 — The Turing Test](#task-2)
3. [Task 3 — Information Content (Binary vs. Ternary)](#task-3)
4. [Task 4 — Entropy Properties](#task-4)
5. [Task 5 — Mississippi Entropy Problem](#task-5)
6. [Task 6 — White Noise & Optimal Code](#task-6)
7. [Task 7 — Code, Codeword, Code Length, Code Value](#task-7)
8. [Task 8 — Roundabout Entropy Problem](#task-8)
9. [Task 9 — Hamming Distance](#task-9)
10. [Task 10 — Traffic Light Redundant Encoding](#task-10)

---

## Task 1 {#task-1}

**Question:**
Name and describe the meaning of the semiotical threedimensionality (three-dimensionality) as well as their extensions and complete the table:
*Benennen Sie mit wenigen Stichpunkten die Bedeutung der semiotischen Dreidimensionalität und deren Erweiterungen und ergänzen Sie folgende Tabelle:*

| ... | Syntax | Sigmatik | ... | Apobetic | ... |
|---|---|---|---|---|---|
| | | | | | driver respects the speed limit of 30 km/h or does not |
| | | | this is the mens toilet. | | |
| | | | | | (musical notation) |

**Answer:**

The **semiotical threedimensionality** refers to the three classic branches of semiotics (the study of signs and symbols), originally defined by Charles Morris:

1. **Syntax** — The relationship **between signs**. It deals with rules for how signs can be combined (grammar, structure, formal rules). *Example:* The rules for forming valid sentences in a language.

2. **Semantics (sometimes called "Sigmatik" in German contexts)** — The relationship **between a sign and what it refers to** (its meaning). It asks: *What does this sign mean?* *Example:* The word "dog" refers to a four-legged animal.

3. **Pragmatics** — The relationship **between a sign and its user/interpreter**. It asks: *How is this sign used in context?* *Example:* Saying "It's cold in here" might mean "Please close the window."

**Extensions (later additions by Morris and others):**

4. **Apobetic** — The relationship between a sign and its **purpose/goal/function**. It asks: *What is the sign trying to achieve?* *Example:* A traffic sign's purpose is to regulate traffic behavior.

5. **Other possible extensions** (depending on source): Syntactics (alternative to Syntax), or further pragmatic subdivisions.

**Completed Table (sample answers):**

| Dimension | Syntax | Sigmatik (Semantics) | Pragmatics | Apobetic |
|---|---|---|---|---|
| Description | Rules between signs | Meaning of signs | Use in context | Purpose/goal |
| Row 1 (speed) | Speed limit sign shape/colour rules | "30 km/h" means max speed | Driver obeys or ignores it | Safety / traffic regulation |
| Row 2 (toilet) | Pictogram design conventions | Image means "men's toilet" | Person interprets it correctly | Guide people to facilities |
| Row 3 (music) | Musical notation grammar | Notes represent pitches/durations | Musician reads and plays it | Convey musical information |

---

## Task 2 {#task-2}

**Question:**
One of the major problems in semantics and pragmatics is their formalization, which is a big challenge to researchers. An example is the Turing test, which has been considered as a proof for artificial intelligence for a long time. Investigate and describe the method and its test procedure and give two points of criticism!
*Eines der großen Problembereiche der Semantik und Pragmatik ist die Formalisierung, die vor allem Forscher in der Informatik...Ein Beispiel ist der Turing-Test...*

**Answer:**

### The Turing Test — Method and Procedure

The **Turing Test** was proposed by Alan Turing in 1950. It is an **imitation game** to determine whether a machine can exhibit intelligent behavior indistinguishable from a human.

**Test Procedure:**
1. A human **evaluator** communicates via text with two entities — one is a human, the other is a machine (computer program).
2. The evaluator does **not know** which is which.
3. The evaluator asks questions and receives answers from both.
4. If the evaluator **cannot reliably distinguish** the machine from the human, the machine is said to have **passed** the Turing Test.
5. Passing the test is considered (by Turing) as evidence that the machine is "thinking" or has artificial intelligence.

### Two Points of Criticism

1. **The Chinese Room Argument (Searle, 1980):** A person inside a room follows rules to manipulate Chinese symbols without understanding Chinese. Similarly, a computer might pass the Turing Test by merely following syntactic rules without any real *understanding* or *semantics*. It simulates understanding but doesn't actually possess it.

2. **Too narrow / behaviorist:** The test only evaluates **external behavior** (text responses). It ignores internal processes, consciousness, true understanding, emotion, or creativity. A machine could pass by clever programming without any genuine intelligence.

---

## Task 3 {#task-3}

**Question:**
Determine the information content of a binary and a ternary character system!
*Bestimmen Sie den Informationsgehalt eines binären bzw. ternären Zeichensystems!*

**Answer:**

### Binary System (2 symbols)

A binary system has 2 possible symbols (e.g., 0 and 1). Each symbol has equal probability:
- p = 1/2 for each symbol

Information content per symbol:
- **H = log₂(2) = 1 bit**

**Explanation (kid-friendly):** With a coin flip (2 outcomes), each outcome gives you **1 bit** of information. One bit = yes/no, on/off, 0/1.

### Ternary System (3 symbols)

A ternary system has 3 possible symbols (e.g., A, B, C). Each symbol has equal probability:
- p = 1/3 for each symbol

Information content per symbol:
- **H = log₂(3) ≈ 1.585 bits**

**Calculation:**