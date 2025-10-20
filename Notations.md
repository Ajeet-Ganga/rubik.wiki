# Rubik’s Cube Move Notation (Standard Singmaster Notation)

## 🔹 Face Turns
| Symbol | Face | Meaning (viewed from your perspective) |
|:-------:|:------|:--------------------------------------|
| **R**  | Right | Turn right face 90° clockwise |
| **R’** | Right | Turn right face 90° counterclockwise |
| **L**  | Left  | Turn left face 90° clockwise |
| **L’** | Left  | Turn left face 90° counterclockwise |
| **U**  | Up (Top) | Turn top face 90° clockwise |
| **U’** | Up (Top) | Turn top face 90° counterclockwise |
| **D**  | Down (Bottom) | Turn bottom face 90° clockwise |
| **D’** | Down (Bottom) | Turn bottom face 90° counterclockwise |
| **F**  | Front | Turn front face 90° clockwise |
| **F’** | Front | Turn front face 90° counterclockwise |
| **B**  | Back  | Turn back face 90° clockwise |
| **B’** | Back  | Turn back face 90° counterclockwise |

---

## 🔹 Double Turns
| Symbol | Meaning |
|:-------:|:--------|
| **R2, U2, F2, etc.** | Turn that face 180° (two quarter turns) |

---

## 🔹 Whole Cube Rotations
| Symbol | Rotation Axis | Description |
|:-------:|:----------------|:--------------|
| **x**  | Around R axis | Rotate entire cube like an **R** turn |
| **y**  | Around U axis | Rotate entire cube like an **U** turn |
| **z**  | Around F axis | Rotate entire cube like an **F** turn |
| **x’**, **y’**, **z’** | — | Counterclockwise versions |

---

## 🔹 Slice (Middle Layer) Turns
| Symbol | Slice | Equivalent Direction |
|:-------:|:--------|:----------------------|
| **M**  | Middle between L–R | Like **L’** |
| **E**  | Middle between U–D | Like **D’** |
| **S**  | Middle between F–B | Like **F** |
| **M’**, **E’**, **S’** | — | Counterclockwise versions |

---

## 💡 Example Algorithm
**Algorithm:** `R U R' U'`  
**Meaning:** Right → Up → Right counterclockwise → Up counterclockwise  
(*Classic used in many solving sequences*)
