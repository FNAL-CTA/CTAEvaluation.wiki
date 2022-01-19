# Motivation

Fermilab has hundreds of petabytes written with Enstore. Most of this data is in CPIO format where each file of interest is stored on tape as a separate file and the file contents are wrapped inside a CPIO header. Enstore uses the "Old Binary Format" of CPIO described here: https://www.systutorials.com/docs/linux/man/5-cpio/

Increasingly functional tests and modifications of CTA are being carried out to get CTA to read this file format (as we currently understand it, there is no need to get CTA to write in this format).

In another difference from CTA, file headers and footers are not used on the tape. So the tape file position of the Nth file in CTA is roughly 3N (header, file, footer) and N in CTA (CPIO file).

# Past (and passed) tests

1. Our first test was to modify the File class in the underlying CASTOR code to both read and write CPIO formatted files, but only for very short files which fit inside the 256 kB buffer size of CASTOR. This was simply taking the file information provided by CASTOR, filling the appropriate fields in the CPIO format, adding a CPIO header and footer to the CASTOR buffer and writing that out to a virtual (MHVTL tape). 

   On reading, the CPIO file is read back, the CPIO header information is accessed and that information is used to return a (short) file back to CASTOR. This only worked for small buffers. However, EOS/CTA checks the file size and checksum of the returned data against what is expected; only successfully returning the same data allows the test to pass.

2. The code for extracting the original file was modified to extract a file which spans multiple 256 kB buffers. Class variables were added to the file reading class to allow the reader to know what kind of buffer it has. (With header, with header and trailer, with trailer, only trailer, or only file content). Each of these is possible depending on how the content and buffer boundaries overlap. This test currently passes for small files (everything fits in a 256 kB buffer). Tests with longer files require a different mechanism to create them. 

# Plan

1. The next logical step is to test reading a variety of lengths of CPIO-wrapped files which fully exercise all the options of where the content ends. We'l explore whether the CASTOR code can be easily modified to write such files (requires keeping track of multiple buffers in a write session). If so, we will do that before proceeding to the next point.

2. A single CPIO-format file plus CERN tape style headers will be copied into the virtual tape using `dd`. CTA metadata and a placeholder EOS file will be made for the content in the CPIO file and the file will be read back successfully.

3. The CASTOR code will be modified to no longer expect the CASTOR/IBM headers and footers. #2 will be repeated in this mode

4. A multifile Enstore formatted "tape" will be copied into the MHVTL "tape". All metadata and placeholders will be created and all the files will be read back.