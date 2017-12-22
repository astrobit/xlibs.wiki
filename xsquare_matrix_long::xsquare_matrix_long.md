1. xsquare_matrix_long(void);
2. xsquare_matrix_long(size_t i_uiN);
3. xsquare_matrix_long(const xsquare_matrix_long &i_cRHO);


Initializes the matrix. For void constructor (1), the matrix is empty. Constructor (2) allocates a matrix of size i_uiN with uninitialized values. Constructor (3) creates a copy of matrix i_cRHO and immediately performs LU decomposition.

# Parameters (1)
None

# Parameters (2)
* i_uiN (size_t): The size of the matrix to allocate.

# Parameters (3)
* i_cRHO (xsquare_matrix_long): The matrix to copy.

# Output
None

# Fault response
None
