# MDI210 - Optimization Methods Project

A Java implementation of two fundamental optimization algorithms: the **Simplex Method** for linear programming and the **Gradient Descent Method** for constrained convex optimization problems.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
  - [Simplex Method](#simplex-method)
  - [Gradient Descent Method](#gradient-descent-method)
- [Problem Definition](#problem-definition)
- [Technical Details](#technical-details)
- [Examples](#examples)
- [Contributors](#contributors)

## 🎯 Overview

This project implements two classic optimization algorithms with interactive graphical user interfaces:

### Simplex Method
An algorithm for solving linear programming problems in standard form. The implementation includes:
- Dictionary-based approach (tableau method)
- Support for two-phase simplex when needed
- Multiple pivot selection strategies
- Bland's anti-cycling rule

### Gradient Descent Method
An iterative optimization algorithm for finding local minima of convex functions subject to linear constraints. Features include:
- Real-time visualization of the descent path
- Support for multiple constraint types
- Karush-Kuhn-Tucker (KKT) conditions verification
- Interactive control panel for algorithm parameters

## ✨ Features

### Simplex Module
- 📊 **Interactive GUI**: Visual representation of the simplex tableau
- 🔄 **Step-by-step execution**: Navigate through each iteration
- 🎯 **Multiple pivot strategies**:
  - First eligible variable (Première)
  - Largest coefficient (Plus Grand)
- 🛡️ **Bland's rule**: Optional anti-cycling protection
- 📁 **File-based problem input**: Load problems from text files
- 🔍 **Two-phase method**: Automatic handling of infeasible initial dictionaries

### Gradient Descent Module
- 🎨 **Graphical visualization**: 2D plot of the objective function and constraints
- 🎯 **Real-time descent**: Watch the algorithm converge to the minimum
- ⏸️ **Pause/Resume controls**: Interactive algorithm execution
- 📐 **Constraint visualization**: Display feasible region boundaries
- ✅ **KKT verification**: Check optimality conditions at the solution
- 🔢 **15 predefined problems**: Ready-to-use test cases (Pb1 through Pb15)

## 📁 Project Structure

```
MDI210 - Mini Projet/
├── src/
│   ├── descente/                    # Gradient Descent Module
│   │   ├── Main.java               # Entry point for descent method
│   │   ├── modele/
│   │   │   ├── Bord.java          # Edge representation
│   │   │   ├── Contrainte.java    # Linear constraint (ax + by ≥ c)
│   │   │   ├── Couple.java        # 2D point/vector representation
│   │   │   ├── Descente.java      # Main descent algorithm
│   │   │   └── Domaine.java       # Feasible region definition
│   │   └── vue/
│   │       ├── ControleurGadgets.java     # Control panel controller
│   │       ├── ControleurPanneauTrace.java # Plot controller
│   │       ├── PanneauGadgets.java        # Control panel UI
│   │       ├── PanneauTrace.java          # Plot panel UI
│   │       └── Vue.java                   # Main view
│   │
│   ├── simplexe/                   # Simplex Method Module
│   │   ├── Main.java              # Entry point for simplex method
│   │   ├── Simplexe.java          # Main simplex algorithm
│   │   ├── Dictionnaire.java      # Simplex dictionary/tableau
│   │   ├── Scenario.java          # GUI scenario handler
│   │   ├── ControleurScenario.java # Scenario controller
│   │   ├── MethodeEntrante.java   # Entering variable selection strategy
│   │   ├── Affichage.java         # Display utilities
│   │   ├── Menu.java              # Menu interface
│   │   ├── Saisie.java            # Input handling
│   │   └── Modifier.java          # Dictionary modification utilities
│   │
│   ├── probleme/                   # Problem Definitions
│   │   ├── Pb.java                # Abstract problem base class
│   │   └── Pb1.java - Pb15.java   # 15 predefined optimization problems
│   │
│   └── matrice/                    # Matrix Utilities
│       └── Matrice.java           # Matrix operations
│
├── out/                            # Compiled classes (generated)
└── README.md                       # This file
```

## 🔧 Prerequisites

- **Java Development Kit (JDK)**: Version 8 or higher
- **Java Swing**: (included in JDK) for GUI components
- **IDE** (optional but recommended): IntelliJ IDEA, Eclipse, or NetBeans

## 📦 Installation

1. **Clone or download the project**:
   ```bash
   git clone <repository-url>
   cd "MDI210 - Mini Projet"
   ```

2. **Compile the project**:
   ```bash
   javac -d out src/**/*.java
   ```

   Or use your IDE's build system.

3. **Verify the compilation**:
   Ensure the `out` directory contains the compiled `.class` files.

## 🚀 Usage

### Simplex Method

1. **Run the Simplex application**:
   ```bash
   java -cp out simplexe.Main
   ```

2. **Load a problem**:
   - Click on the file selection dialog
   - Navigate to the `pbs` directory (if available)
   - Select a problem file (text format)

3. **Configure options**:
   - **Entering variable method**: Choose between "Première" (first eligible) or "Plus Grand" (largest coefficient)
   - **Bland's rule**: Enable to prevent cycling

4. **Execute the algorithm**:
   - Click "Suivant" (Next) to advance one iteration
   - Click "Continuer" (Continue) to run to completion
   - Watch the dictionary update in real-time

5. **Problem file format**:
   ```
   <number_of_variables> <number_of_constraints>
   <c1> <c2> ... <cn>           # Objective function coefficients
   <a11> <a12> ... <a1n> <b1>   # Constraint 1: a11*x1 + a12*x2 + ... ≤ b1
   <a21> <a22> ... <a2n> <b2>   # Constraint 2
   ...
   ```

### Gradient Descent Method

1. **Run the Gradient Descent application**:
   ```bash
   java -cp out descente.Main
   ```

2. **Select a problem**:
   - Use the dropdown menu to select from Pb1 through Pb15
   - Each problem has a different objective function and constraint set

3. **Set initial point**:
   - Click on the plot to set the starting point
   - Ensure the point is within the feasible region

4. **Configure parameters**:
   - **Delay**: Adjust the visualization speed (in milliseconds)
   - **Threshold**: Set the stopping criterion (gradient norm)

5. **Run the algorithm**:
   - Click "Démarrer" (Start) to begin the descent
   - Click "Suspendre" (Pause) to pause execution
   - Click "Reprendre" (Resume) to continue
   - Click "Arrêter" (Stop) to terminate

6. **Interpret results**:
   - The red path shows the descent trajectory
   - Blue lines represent active constraints
   - Green point indicates the current position
   - KKT conditions are displayed in the control panel

## 📝 Problem Definition

### Creating a Custom Problem for Gradient Descent

Extend the `Pb` abstract class:

```java
package probleme;

import descente.modele.Contrainte;
import descente.modele.Couple;
import descente.modele.Domaine;
import java.util.ArrayList;

public class PbCustom extends Pb {
    public PbCustom() {
        // Define constraints: ax + by ≥ c
        ArrayList<Contrainte> contraintes = new ArrayList<>();
        contraintes.add(new Contrainte(1, 0, 0));    // x ≥ 0
        contraintes.add(new Contrainte(0, 1, 0));    // y ≥ 0
        contraintes.add(new Contrainte(-1, -1, -10)); // x + y ≤ 10
        domaine = new Domaine(contraintes, true);
    }

    // Define the objective function: f(x, y)
    public double f(Couple P) {
        return P.x * P.x + P.y * P.y;  // f(x,y) = x² + y²
    }
    
    // Define the gradient: ∇f(x, y)
    public Couple gradientf(Couple P) {
        double valx = 2 * P.x;  // ∂f/∂x
        double valy = 2 * P.y;  // ∂f/∂y
        return new Couple(valx, valy);
    }
    
    public String toString() {
        return "f = x² + y²\n" + super.toString();
    }
}
```

### Creating a Simplex Problem File

Create a text file (e.g., `problem.txt`) with the following format:

```
3 2
-2 -3 -1
1 2 3 5
2 1 1 4
```

This represents:
- Maximize: z = 2x₁ + 3x₂ + x₃
- Subject to: x₁ + 2x₂ + 3x₃ ≤ 5
- Subject to: 2x₁ + x₂ + x₃ ≤ 4
- xᵢ ≥ 0

## 🔬 Technical Details

### Algorithms Implemented

#### Simplex Method
- **Dictionary representation**: Uses a tableau-based approach where each row represents a basic variable
- **Phase I**: If the initial dictionary is not feasible, introduces an artificial variable
- **Phase II**: Optimizes the original objective function
- **Pivoting**: Exchanges a basic and non-basic variable
- **Optimality test**: Checks if all reduced costs are non-negative
- **Unboundedness test**: Detects when the problem has no finite optimum

#### Gradient Descent
- **Direction selection**: Uses the negative gradient direction
- **Step size**: Computes optimal step length using line search
- **Constraint handling**: Projects onto constraint boundaries when necessary
- **Convergence criterion**: Stops when gradient norm < threshold
- **KKT conditions**: Verifies first-order optimality conditions

### Key Classes

#### `Dictionnaire.java`
Represents a simplex dictionary with:
- `D`: 2D array storing the tableau
- `tabVarBase`: Array of basic variable indices
- `tabVarHorsBase`: Array of non-basic variable indices
- Methods for pivoting, testing optimality, and phase transitions

#### `Descente.java`
Implements gradient descent with:
- `effectuer()`: Main descent loop
- `prochaineDirection()`: Computes descent direction
- `pointSuivantDescente()`: Finds next point along descent direction
- Observer pattern for real-time visualization

#### `Domaine.java`
Defines the feasible region:
- List of linear constraints
- Methods to check point feasibility
- Intersection computation with line segments

#### `Matrice.java`
Utility class for matrix operations:
- Matrix multiplication
- Transpose
- Determinant calculation
- Row operations

### Design Patterns

- **Observer Pattern**: `Descente` notifies `Vue` for real-time updates
- **Model-View-Controller**: Separation between algorithm logic, UI, and control
- **Strategy Pattern**: Multiple pivot selection strategies in Simplex
- **Template Method**: Abstract `Pb` class defines problem structure

## 📊 Examples

### Example 1: Simple Linear Program (Simplex)

**Problem**: Maximize z = 2x₁ + 3x₂
- Subject to: x₁ + 2x₂ ≤ 4
- Subject to: x₁ + x₂ ≤ 3
- x₁, x₂ ≥ 0

**Solution**: Optimal at (2, 1) with z = 7

### Example 2: Quadratic Optimization (Gradient Descent)

**Problem Pb1**: Minimize f(x, y) = exp(x + y) + x² + 2y²
- Subject to: -2x + y ≥ 0
- Subject to: -y ≥ 0
- Subject to: x + y ≥ 4

The gradient descent method finds the constrained minimum on the boundary.

### Example 3: Pb5 (Rosenbrock Valley)

**Problem**: Minimize f(x, y) = (1 - x)² + 100(y - x²)²
- With constraints forming a bounded region

This classic test problem demonstrates the algorithm's ability to navigate narrow valleys.

## 🎓 Academic Context

This project was developed as part of the **MDI210** course at **Telecom Paris**, focusing on optimization methods and their practical implementation. It serves as an educational tool to understand:

- Linear programming fundamentals
- Convex optimization theory
- Numerical optimization algorithms
- Software engineering for scientific computing

## 🤝 Contributors

- **Course**: MDI210 - Optimization Methods
- **Institution**: Telecom Paris
- **Year**: 2024-2025

## 📄 License

This project is part of academic coursework at Telecom Paris. Please refer to the institution's guidelines regarding code usage and distribution.

## 🐛 Known Issues

- Numerical precision: Very small values (< 10⁻¹²) are treated as zero
- GUI responsiveness: Long-running optimizations may temporarily freeze the interface
- File encoding: Problem files should use UTF-8 encoding

## 🔮 Future Enhancements

- [ ] Add support for inequality constraints in Simplex (currently only ≤)
- [ ] Implement interior point method
- [ ] Add 3D visualization for gradient descent
- [ ] Export optimization trajectory to CSV
- [ ] Add more sophisticated line search methods (Armijo, Wolfe conditions)
- [ ] Support for unconstrained optimization (BFGS, conjugate gradient)

## 📞 Support

For questions or issues related to this project, please contact the course instructors or refer to the MDI210 course materials.

---

**Note**: This README assumes basic knowledge of optimization theory. For theoretical background, please refer to the MDI210 course lectures and textbooks.

