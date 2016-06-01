# Build Notes:

These notes are intended to help build NamicExternalProjects (NEP).  NEP is a fast developing project, and these notes are almost certainly out of date.

## NEON
The following instructions work on 2016-06-01,  Earlier cmake versions may/may not work. Earlier compilers may/may not work.



1. Use modern "batteries included" python distribution (recommend Anaconda 2.7 ... Python 3.4 should work, but not tested)
1. Install Intel's TBB libraries in a location where they can be linked against  (Version 4.4 or greater)
2. Use modern CMake executable (Version 3.2 or newer).
3. Use a modern compiler (gcc) with C++11 support (gcc 2.8 or newer)
`
## 20141026 Setup for compilations -- recommend adding to your .bashrc file
module load gcc/4.8.2
export CC=$(which gcc)
export CXX=$(which g++)
`


`
## Should be next to the git clone of NamicExternalProjects

mkdir -p NEP-11 

CC=$(which gcc) CXX=$(which g++) cmake -DCMAKE_CXX_STANDARD:STRING=11 -DTBB_ROOT:PATH=${TBB_UNCOMPRESS_DIRCTORY}/tbb44_20151115oss/ ../NAMICExternalProjects/

#OPTIONAL:

qlogin -pe smp 16 -q UI


make -j 16

`