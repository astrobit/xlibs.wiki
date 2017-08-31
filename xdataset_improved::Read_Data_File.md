`void Read_Data_File(std::string i_lpszFilename, bool i_bWhitespace_Separated_Columns, char i_chColumn_Separator, size_t i_tHeader_Lines)`

This routine reads a data set from an ASCII file.

# Parameters
* `i_lpszFilename` (`std::string`): the name and full path to the file to read
* `i_bWhitespace_Separated_Columns` (`bool`): set to true if the columns are separated by white space (spaces or tab)
* \[optional\] `i_chColumn_Separator` (`char`): the separator between columns if the file is not whitespace separated. Default value = 0.
* \[optional\] `i_tHeader_Lines` (unsigned int): the number of lines in the file to ignore as column headers. Default value = 1.

# Output
None

# Fault response
There will be error information output to stderr if there is a fault. errno is not set.
