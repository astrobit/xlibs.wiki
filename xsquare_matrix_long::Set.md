1. void Set(size_t i_uiRow, size_t i_uiColumn, const long double &i_dValue)
2. void Set(size_t i_uiColumn, const xvector_long &i_vColumn_Values)

Set an element (1) or column vector (2) of the matrix. If the value(s) change then the LU matrix will be invalidated but not recomputed.

# Parameters (1)
* i_uiRow (size_t): the row (0 indexed) in which to set the entry.
* i_uiColumn (size_t): the column (0 indexed) in which to set the entry.
* i_dValue (long double): the value to set.

# Parameters (2)
* i_uiColumn (size_t): the column (0 indexed) in which to set the entry.
* i_vColumn_Values (xvector_long): a vector of values, the vector will replace the specified column.

# Output
None

# Fault response
If the row or column are out of bounds no values are modified.