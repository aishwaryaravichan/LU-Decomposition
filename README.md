# LU Decomposition 

## AIM:
To write a program to find the LU Decomposition of a matrix.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
---
### 1. LU Decomposition (printing L and U)

#### Algorithm (4 steps):

#### Read the matrix A.

#### Perform LU decomposition of A to obtain P, L, and U.

#### Extract L (lower-triangular) and U (upper-triangular) matrices.

#### Display L and U.
---
### 2. Solving AX = B using LU Decomposition

#### Algorithm (4 steps):

#### Read matrices A and B and perform LU decomposition to get P, L, U.

#### Compute Pb by multiplying Pᵀ with B.

#### Solve the forward substitution Ly = Pb.
#### Solve the backward substitution Ux = y and print x.

## Program:
(i) To find the L and U matrix
```
/*
'''Program to find L and U matrix using LU decomposition.
Developed by: AISHWARYA R
RegisterNumber: 21222504003
'''
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu
A= np.array(eval(input()))
P,L,U=lu(A)
print(L)
print(U)
*/
```
(ii) To find the LU Decomposition of a matrix
```
/*
'''Program to solve a matrix using LU decomposition.
Developed by: AISHWARYA R
RegisterNumber: 212225040013
'''
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu_factor, lu_solve
A=np.array(eval(input()))
b=np.array(eval(input()))
lu, piv=lu_factor(A)
X=lu_solve((lu,piv),b)
print(X)
*/
```

## Output:
<img width="1320" height="388" alt="Screenshot 2026-11-04 123247" src="https://github.com/user-attachments/assets/9d813d62-ebbd-4b9c-b963-21ccb47e9768" />

<img width="1326" height="212" alt="Screenshot 2026-11-04 123304" src="https://github.com/user-attachments/assets/01c115ec-129e-415a-897c-76350028d9b9" />


## Result:
Thus the program to find the LU Decomposition of a matrix is written and verified using python programming.

