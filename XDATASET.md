The following routines are available in xio

## Basic
* [[XDATASET|XDATASET_constructor]] (constructor)
* [[~XDATASET|XDATASET_destructor]] (destructor)

## Size manipulation
* [[Allocate|xdataset_Allocate]]
* [[Deallocate|xdataset_Deallocate]]
* [[Add_Rows|xdataset_Add_Rows]]
* [[Add_Columns|xdataset_Add_Columns]]

## Status
* [[GetNumColumns|xdataset_GetNumColumns]]
* [[GetNumElements|xdataset_GetNumElements]]
* [[GetNumRows|xdataset_GetNumElements]]

## Data manipulation
* [[operator =|xdataset_eq]]
* [[Zero|xdataset_zero]]
* [[SetElement|xdataset_SetElement]]
* [[GetElement|xdataset_GetElement]]
* [[GetElementArray|xdataset_GetElementArray]]

## Data status
* [[IsElementEmpty|xdataset_IsElementEmpty]]
* [[GetElementEmptyArray|xdataset_GetElementEmptyArray]]

## File headers
* [[GetHeaderLine|xdataset_GetHeaderLine]]
* [[SetHeaderLines|xdataset_SetHeaderLines]]
* [[SetHeaderLine|xdataset_SetHeaderLine]]

## I/O
* [[TestDataFileBin|xdataset_TestDataFileBin]]
* [[ReadDataFile|xdataset_ReadDataFile]]
* [[ReadDataFileBin|xdataset_ReadDataFileBin]]
* [[SaveDataFileCSV|xdataset_SaveDataFileCSV]]
* [[SaveDataFileBin|xdataset_SaveDataFileBin]]
* [[PrintLine|xdataset_PrintLine]]
* [[TransferMPIBCast|xdataset_TransferMPIBCast]]
* [[TransferMPI|xdataset_TransferMPI]]
