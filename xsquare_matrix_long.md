## Public methods
* [[constructor|xsquare_matrix_long::xsquare_matrix_long]]
* [[destructor|xsquare_matrix_long::~xsquare_matrix_long]]
### Sizing
* [[Set_Size|xsquare_matrix_long::Set_Size]] - set dimension of the matrix
* [[Get_Size|xsquare_matrix_long::Get_Size]] - get dimension of the matrix
* [[size|xsquare_matrix_long::size]] -- get dimension of the matrix, used for compatability with stl
### Element access
* [[Set|xsquare_matrix_long::Set]] -- set an element in the matrix
* [[Get|xsquare_matrix_long::Get]] -- get an element from the matrix
* [[GetColumn|xsquare_matrix_long::GetColumn]] -- get an column vector from the matrix
* [[Element_Add|xsquare_matrix_long::Element_Add]] -- add a value to an element in the matrix
### Common matrix operations
* [[Identity|xsquare_matrix_long::Identity]] -- load the identity matrix
* [[Zero|xsquare_matrix_long::Zero]] -- load zeroes to all element
* [[Create_Rotation_Matrix|xsquare_matrix_long::Create_Rotation_Matrix]] -- creates a rotation matrix with the specified Euler angles
* [[Transpose|xsquare_matrix_long::Transpose]] -- transpose the matrix
* [[Invert_LUD|xsquare_matrix_long::Invert_LUD]] -- matrix inverse using LU decomposition method
* [[Inverse_GJ|xsquare_matrix_long::Inverse_GJ]] -- matrix inverse using Gauss-Jordanian elimination
* [[Get_Eigenvector|xsquare_matrix_long::Get_Eigenvector]] -- gets an eigenvector of the matrix
### Matrix operators
* [[operator =|xsquare_matrix_long::operator =]] -- copy operator
* [[operator *= (matrix)|xsquare_matrix_long::operator *= (matrix)]] -- multiply and copy operator
* [[operator * (matrix)|xsquare_matrix_long::operator * (matrix)]] -- multiply operator
* [[operator += (matrix)|xsquare_matrix_long::operator += (matrix)]] -- addition and copy operator
* [[operator + (matrix)|xsquare_matrix_long::operator += (matrix)]] -- addition operator
* [[operator -= (matrix)|xsquare_matrix_long::operator -= (matrix)]] -- subtraction and copy operator
* [[operator - (matrix)|xsquare_matrix_long::operator - (matrix)]] -- subtraction operator
### Vector operators
* [[operator * (vector)|xsquare_matrix_long::operator * (vector)]] -- multiply operator
### Scalar operators
* [[operator *= (scalar)|xsquare_matrix_long::operator *= (scalar)]] -- multiply and copy operator
* [[operator * (scalar)|xsquare_matrix_long::operator * (scalar)]] -- multiply operator
### Row operations
* [[Scale_Row|xsquare_matrix_long::Scale_Row]] -- multiply a row my a scalar
* [[Add_Rows|xsquare_matrix_long::Add_Rows]] -- add two rows of a matrix together
* [[Swap_Rows|xsquare_matrix_long::Swap_Rows]] -- swap the order of two rows in the matrix
### Output
* [[Print|xsquare_matrix_long::Print]] -- print the matrix to file or console
### Testing
* [[is_inf|xsquare_matrix_long::is_inf]] -- returns true if any element is infinity
* [[is_nan|xsquare_matrix_long::is_nan]] -- returns true if any element is Not a Number (nan)
### Other matrix / computational operations
* [[Back_Substituion|xsquare_matrix_long::Back_Substituion]] -- perform back substitution
* [[Forward_Substitution|xsquare_matrix_long::Foward_Substituion]] -- perform forward substitution
* [[Solve_GEb|xsquare_matrix_long::Solve_GEb]] -- Perform Gaussian elimination with back substitution
* [[Perform_LU_Decomposition|xsquare_matrix_long::Perform_LU_Decomposition]] -- Generate L and U matrices for this matrix
