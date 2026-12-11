# Gaussian Elimination

## AIM:
To write a program to find the solution of a matrix using Gaussian Elimination.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
1. Start the program and read the number of equations and coefficients of the augmented matrix.
2. Convert the matrix into an upper triangular matrix using Gaussian Elimination.
3. Apply back substitution to find the values of the unknown variables.
4. Display the final solution and stop the program.

## Program:
```
Program to solve a matrix using Gaussian elimination without partial pivoting.
Developed by: VARSHA S
RegisterNumber: 212225040482

import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
import sys

data=sys.stdin.read().split()
index=0
n=int(data[index])
index+=1
a=np.zeros((n,n+1))
x=np.zeros(n)
for i in range(n):
    for j in range(n+1):
        a[i][j]= float(data[index])
        index+=1
  
for i in range(n):  
    if a[i][i]==0.0:
        sys.exit()
    for j in range(i+1,n):
        ratio=a[j][i]/a[i][i]
    
        for k in range(n+1):
            a[j][k]=a[j][k]-ratio*a[i][k]

x[n-1]=a[n-1][n]/a[n-1][n-1]

for i in range(n-2,-1,-1):
    x[i]=a[i][n]
    
    for j in range(i+1,n):
        x[i]=x[i]-a[i][j]*x[j]
    x[i]=x[i]/a[i][i]
for i in range(n):
    print('X%d = %0.2f '%(i,x[i]),end='')
        
        
```

## Output:



<img width="1232" height="588" alt="image" src="https://github.com/user-attachments/assets/b218b8c0-2963-46d4-b65a-2823084a54a7" />



## Result:
Thus the program to find the solution of a matrix using Gaussian Elimination is written and verified using python programming.

