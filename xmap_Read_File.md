void	Read_File(const char * i_lpszFilename)

Read from a file.  The file is expected to have a format like

    parameter1_name = parameter1_value
    parameter2_name parameter2_value
    \# comment

The value may have any type.  Comment lines (lines starting with \#) are ignored. Parameter names must not contain spaces. '=' sign may or may not have surrounding spaces (i.e. pname1=pvalue1, pname2 =pvalue2, pname3= pvalue3, and pname4 = pvalue4 are all acceptable).

# Parameters
* i_lpszFilename (const char *): full path and filename to the file to read.

# Outputs
None.

# Fault response
None.