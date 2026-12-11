# Norm of a matrix
## Aim
To write a program to find the 1-norm, 2-norm and infinity norm of the matrix and display the result in two decimal places.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
	1. Get the input matrix using np.array()   
    2. Find the 2-norm of the matrix using np.linalg.norm()
	3. Print the norm of the matrix in two decimal places.
## Program:

# Register No:26012358
# Developed By:santhosh.p
# 1-Norm of a Matrix
```
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
A = np.array(eval(input()))
norm1=np.linalg.norm(A,1)
print(norm1)




# 2-Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
A=np.array(eval(input()))
norm1=np.linalg.norm(A,2)
print("{:.2f}".format(norm1))



# Infinity Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
A=np.array(eval(input()))
norm1=np.linalg.norm(A,np.inf)
print("{:.2f}".format(norm1))




```
## Output:
### 1-Norm of a Matrix
<img width="1060" height="179" alt="image" src="https://github.com/user-attachments/assets/52bde70c-ae6d-4a2c-8d3b-b51141c9265e" />


### 2-Norm of a Matrix
<img width="1058" height="219" alt="image" src="https://github.com/user-attachments/assets/10a46f9e-316f-441c-bf16-6d13fea02adf" />

### Infinity Norm of a Matrix
<img width="1045" height="182" alt="image" src="https://github.com/user-attachments/assets/bc27cb84-b604-4c1d-aa37-798b32d73f37" />


## Result
Thus the program for 1-norm, 2-norm and Infinity norm of a matrix are written and verified.
