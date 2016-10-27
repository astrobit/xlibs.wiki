unsigned int xParse_Command_Line_UInt(int iArgC,const char * lpszArgV[],const char * i_lpszOption, unsigned int i_uiDefault_Value)


Processes the command line paramters, for a specific option (specified by parameter i_lpszOption), and resolves the value as an unsigned integer. The command line may have one of the following forms:
* `a.out --a = 1`
* `a.out --a= 1`
* `a.out --a =1`
* `a.out --a=1`

where `a.out` is the program being run, `--a` is the command line option, and the value of `a` is 1.

# Parameters
* iArgC (int): Number of command line argument values in the list
* lpszArgV (const char * []): array of pointers to command line argument paramters
* i_lpszOption (const char *): zero-terminated string of the option to search for

# Output
* (unsigned int): user specified value of the command line paramter

# Fault response
None
