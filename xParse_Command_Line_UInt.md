unsigned int xParse_Command_Line_UInt(int iArgC,const char * lpszArgV[],const char * i_lpszOption, unsigned int i_uiDefault_Value)


Processes the command line paramters, for a specific option (specified by parameter i_lpszOption), and resolves the value as an unsigned integer. The command line may have one of the following forms:
* `a.out --a = 1 ... <other options>`
* `a.out --a= 1 ... <other options>`
* `a.out --a =1 ... <other options>`
* `a.out --a=1 ... <other options>`

where `a.out` is the program being run, `--a` is the command line option, and the value of `a` is 1. There is no limitation to the form of the option - i.e. `--param`, `-param`, `*param`, and `param` would all be processed.

# Parameters
* iArgC (int): Number of command line argument values in the list
* lpszArgV (const char * []): array of pointers to command line argument parameters
* i_lpszOption (const char *): zero-terminated string of the option to search for

# Output
* (unsigned int): user specified value of the command line parameter

# Fault response
None
