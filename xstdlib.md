xstdlib consists of the following routines

bool xTest_Prime(unsigned int i_uiI);

void		xrand_Set_Type(XRAND_TYPE eType); // select random number generator

XRAND_TYPE	xrand_Get_Type(void); // get random number generator type

unsigned int	xsrand(unsigned int iSeed); //seed the random number generator

unsigned int	xrsrand(void); // randomly seed the random number generator

unsigned int		xrand(void); // generate a random number between -(XRANDMAX - 1) and (XRANDMAX - 1)

double	xrand_d(void); // generate number between 0 and 1

double	xrand_dm(void); // genearte number between -1 and 1

void	xrand_gauss_bm(double & o_dY1,double & o_dY2, const double &i_dSigma_Y1 = 1.0, const double &i_dSigma_Y2 ); // generates two gaussian random numbers with mean = 0 and standard deviation 1

double	xrand_gauss(const double & i_dMean = 0.0, const double &i_dStDev = 1.0); // generate a single gaussian random number with given mean and standard deviation

unsigned int		xrandmax(void);

XRANDMAX

double XRoundNearest(const double & i_dValue, const double &i_dRound_To);

double XRoundUp(const double & i_dValue, const double &i_dRound_To);

double XRoundDown(const double & i_dValue, const double &i_dRound_To);

// Round an unsigned integer to the nearest power of 2 (i.e. 1->1, 2->2, 3->4)

void XRound2(unsigned int &i_uiValue);

// round an unsigned integer to nearest multiple of 4096

void XRound4k(unsigned int &i_uiValue);


class XSTRING

bool xIsANumber(const char * lpString);

bool xIsAScientificNumber(const char * i_lpszString);

bool xIsWhitespace(const char * lpString);

char * xPassWhitespace(const char * lpString);

char * xPassNumber(const char * lpString);

char * xPassSeparator(const char * lpString);

char * xPassSeparator(const char * lpString, char chSeparator);

char * xPassString(const char * lpString,char chString_Identifier);

double	xGetNumberFromEndOfString(const char * i_lpszString);

char *	xGetLastWordInString(const char * i_lpszString);

const char * xParse_Command_Line_Data_Ptr(int iArgC,const char * lpszArgV[],const char * i_lpszOption);

bool xParse_Command_Line_Exists(int iArgC,const char * lpszArgV[],const char * i_lpszOption);
double xParse_Command_Line_Dbl(int iArgC,const char * lpszArgV[],const char * i_lpszOption, const double &dDefault_Value);

bool xParse_Command_Line_Bool(int iArgC,const char * lpszArgV[],const char * i_lpszOption, const double &bDefault_Value);

unsigned int xParse_Command_Line_UInt(int iArgC,const char * lpszArgV[],const char * i_lpszOption, unsigned int i_uiDefault_Value);

int xParse_Command_Line_Int(int iArgC,const char * lpszArgV[],const char * i_lpszOption, int i_uiDefault_Value);

void xParse_Command_Line_String(int iArgC,const char * lpszArgV[],const char * i_lpszOption, char * o_lpszParameter, unsigned int i_uiMax_Parameter_Size, const char * i_lpszDefault_Value);


void xRomanNumeralGenerator(char * lpszResult, unsigned int uiI);

void xGet_Element_Symbol(unsigned int i_uiAtomic_Number, char * o_lpszElement_Symbol); // o_lpszElement_Symbol must be of size char [3] or longer; some elements require char [4]

unsigned int xChoose_Allocation_Size_Word_Aligned(unsigned int i_uiNumber_Of_Elements, unsigned int i_uiElement_Size);

unsigned int xChoose_Allocation_Size_Word_Aligned_Quiet(unsigned int i_uiNumber_Of_Elements, unsigned int i_uiElement_Size);

template <typename T> unsigned int xChoose_Allocation_Size_Word_Aligned(unsigned int i_uiNumber_Of_Elements)

template <typename T> unsigned int xChoose_Allocation_Size_Word_Aligned_Quiet(unsigned int i_uiNumber_Of_Elements)


unsigned long long XMin_ui64(unsigned int i_uiNum_Parameters,...);

long long XMin_i64(unsigned int i_uiNum_Parameters,...);

unsigned int XMin_ui(unsigned int i_uiNum_Parameters,...);

int XMin_i(unsigned int i_uiNum_Parameters,...);

unsigned short XMin_us(unsigned int i_uiNum_Parameters,...);

short XMin_s(unsigned int i_uiNum_Parameters,...);

unsigned char XMin_uc(unsigned int i_uiNum_Parameters,...);

char XMin_c(unsigned int i_uiNum_Parameters,...);

double XMin_d(unsigned int i_uiNum_Parameters,...);

float XMin_f(unsigned int i_uiNum_Parameters,...);

unsigned long long XMax_ui64(unsigned int i_uiNum_Parameters,...);

long long XMax_i64(unsigned int i_uiNum_Parameters,...);

unsigned int XMax_ui(unsigned int i_uiNum_Parameters,...);

int XMax_i(unsigned int i_uiNum_Parameters,...);

unsigned short XMax_us(unsigned int i_uiNum_Parameters,...);

short XMax_s(unsigned int i_uiNum_Parameters,...);

unsigned char XMax_uc(unsigned int i_uiNum_Parameters,...);

char XMax_c(unsigned int i_uiNum_Parameters,...);

double XMax_d(unsigned int i_uiNum_Parameters,...);

float XMax_f(unsigned int i_uiNum_Parameters,...);