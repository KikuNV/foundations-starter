# The Problem {#sec:intro}

A particle from $0\leq x \leq2\pi$ is following the path of:
$$\begin{equation}
    y=sin(x)
\end{equation}$$ This particle is experiencing a force that can be
modeled as: $$\begin{equation}
    \vec{F}=e^x\hat{i}+y^2\hat{j}
\end{equation}$$ What is the work done as the particle moves along this
path?

## y and $\vec{F}$ in SymPy 

VERY IMPORTANT FIRST STEP: Make sure you know how to important a module.
Try adding the math module to your document. Then, we must create a
variable that will be our y and $\vec{F}$. Go to the function
**theProblem()** in the HW.

## Making $y=sin(x)$

Adding y to our equation seems easiest! Let create a variable that
serves as our y.\
Remember:

- to call a function from the module math, you must use math.function

- notice that we've used x = 0 as a placeholder for our x value

## making $\vec{F}$

- will add more here on how to add vectors as multiple variables in
  sympy

# letSimplfy

first goal is to get both equations in terms of x the next step would be
taking the derivative of y to get ds

# integrals in the solutions

- now we can take the integral of F and ds in the bounds o to 2pi

- 

Fully worked out solution in writing below:

# In class activity Draft

\] You will determine this via the following steps:

1.  Edit the grades file to exclude students who did not submit any work
    (those who received a zero)

2.  Determine the number of people who did submit work, add up all their
    grades then divide to determine the mean, using a loop.

3.  Organize the dictionary into a list that has the grades sorted
    highest to lowest. Find the middlemost grade or the median of that
    list

4.  Using our list, determine the amount of people who received lower
    than a 70% divided by the total amount of people to determine the
    percentage fo the class who did not received a passing grade.
