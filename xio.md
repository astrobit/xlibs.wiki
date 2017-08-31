xio consists of four classes:

[[xdataset_improved]]: a matrix of any type data that does not require advance knowledge of data type; the data type is determined automatically based on content of each element / cell. Does not currently include MPI support or linear algebra operations. Unlike xdataset and xdataset_advanced, xdataset_improved allows for rows of differing length. 

[[XDATASET]]: a matrix of double precision values with routines for reading and saving to a file as well as transferring contents via MPI. linear algebra operations are not defined. Individual elements of the matrix may be empty.

[[XDATASET_ADVANCED]]: OBSOLETE - xdataset_improved is a replacement for XDATASET_ADVANCED. XDATASET_ADVANCED is similar to [[XDATASET]], but also allows each column of the matrix to be any data type.  User may specify data type for each column, or allow software to guess when reading the file.

[[XMAP]]: maps a name (key) to a value. Similar to std::map, but includes routines for reading information from a file as well as getting the value as any basic data type.