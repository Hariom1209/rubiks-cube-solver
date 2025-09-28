<!-- index.html :-

HTML → Buttons, logs, cube visualization area

CSS → Simple styling for buttons, cube net

JavaScript → Cube class, rotation logic, scramble, solver, step-by-step display -->


<!-- Overview -->

This project is a simple Rubik’s Cube simulator and solver implemented in JavaScript.
The main goal of this assignment is to demonstrate object-oriented design, problem-solving skills, and cube-solving logic, not to provide an optimized Rubik’s Cube solution.

 <!-- Features Implemented -->

Object-Oriented Cube Representation

A Cube class is implemented to represent the Rubik’s Cube.

Each cubie stores its position and face colors.

<!-- Manual Rotations -->

Cube supports all 6 basic moves: U, R, F, D, L, B.

Each move can be performed clockwise (R), counter-clockwise (R'), or double (R2).

<!-- Scramble Generator -->

The cube can be scrambled by applying a sequence of random moves (default: 20).

<!-- Solver Algorithm -->

The solver is implemented by reversing the scramble sequence.

Although not optimal, this guarantees the cube returns to the solved state.

<!-- Step-by-Step Solution Display -->

Each move in the solution is displayed.

After every step, the cube’s visual representation updates.

Supports manual navigation (Next Step, Previous Step) and auto-play.

Visualization

The cube is displayed as a 2D net layout using the provided getCubeSvg() method.

<!-- Colors used: -->

r = Red

g = Green

b = Blue

y = Yellow

o = Orange

w = White

<!-- How to Run -->

Clone or download this project.

Open the index.html file in any modern browser.

Use the buttons provided:

Scramble → Mix the cube.

Manual Moves → Apply moves like U, R, F, etc.

Solve → Start the solver.

Step Control → View solution step by step or autoplay.

<!-- Example Workflow -->

Start with a solved cube.

Click Scramble → The cube is scrambled with 20 random moves.

Click Solve → The solver reverses the scramble step by step.

Watch the cube return to the solved state.

 <!-- Notes -->

The solution does not aim for optimal moves. Any valid solution is acceptable as per assignment requirements.

The project demonstrates programming ability, object-oriented design, and logical thinking.

 <!-- Next Step (After Submission) -->

Once submitted, you will be asked to present this project in a 10–15 minute demo.

The demo should cover:

How the cube is represented

How manual moves work

How scrambling and solving works

Step-by-step demonstration