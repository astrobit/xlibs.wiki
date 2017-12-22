## Public methods
* [[constructor]]
* [[destructor]]
* [[Set_Size]] - set dimension of the matrix
* [[Get_Size]] - get dimension of the matrix
* [[size]] -- get dimension of the matrix, used for compatability with stl
* [[Set]] -- set an element in the matrix
* [[Get]] -- get an element from the matrix
* [[GetColumn]] -- get an column vector from the matrix
* [[Element_Add]] -- add a value to an element in the matrix
* [[operator =]] -- copy operator
* [[operator *= (matrix)]] -- multiply and copy operator
* [[operator * (matrix)]] -- multiply operator
* [[operator += (matrix)]] -- addition and copy operator
* [[operator + (matrix)]] -- addition operator
* [[operator -= (matrix)]] -- subtraction and copy operator
* [[operator - (matrix)]] -- subtraction operator
* [[operator *= (scalar)]] -- multiply and copy operator
* [[operator * (scalar)]] -- multiply operator
* [[Identity]] -- load the identity matrix
* [[Zero]] -- load zeroes to all element
* [[Scale_Row]] -- multiply a row my a scalar
* [[Add_Rows]] -- add two rows of a matrix together
* [[Swap_Rows]] -- swap the order of two rows in the matrix
* [[Inverse_GJ]] -- matrix inverse using Gauss-Jordanian elimination
* [[Back_Substituion]] -- perform back substitution
* [[Forward_Substitution]] -- perform forward substitution
* [[Solve_GEb]] -- Perform Gaussian elimination with back substitution
* [[Perform_LU_Decomposition]] -- Generate L and U matrices for this matrix
* [[Invert_LUD]] -- matrix inverse using LU decomposition method
* [[Print]] -- print the matrix to file or console
* [[Create_Rotation_Matrix]] -- creates a rotation matrix with the specified Euler angles
* [[Transpose]] -- transpose the matrix
* [[is_inf]] -- checks if any element is infinity
* [[is_nan]] -- checks if any element is Not a Number (nan)
* [[Get_Eigenvector]] -- gets an eigenvector of the matrix
