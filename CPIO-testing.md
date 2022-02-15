# Motivation

Fermilab has hundreds of petabytes written with Enstore. Most of this data is in CPIO format where each file of interest is stored on tape as a separate file and the file contents are wrapped inside a CPIO header. Enstore uses the "Old Binary Format" of CPIO described here: https://www.systutorials.com/docs/linux/man/5-cpio/

Increasingly functional tests and modifications of CTA are being carried out to get CTA to read this file format (as we currently understand it, there is no need to get CTA to write in this format).

In another difference from CTA, file headers and footers are not used on the tape. So the tape file position of the Nth file in CTA is roughly 3N (header, file, footer) and N in CTA (CPIO file).

# Past (and passed) tests

1. Our first test was to modify the File class in the underlying CASTOR code to both read and write CPIO formatted files, but only for very short files which fit inside the 256 kB buffer size of CASTOR. This was simply taking the file information provided by CASTOR, filling the appropriate fields in the CPIO format, adding a CPIO header and footer to the CASTOR buffer and writing that out to a virtual (MHVTL tape). 

   On reading, the CPIO file is read back, the CPIO header information is accessed and that information is used to return a (short) file back to CASTOR. This only worked for small buffers. However, EOS/CTA checks the file size and checksum of the returned data against what is expected; only successfully returning the same data allows the test to pass.

2. The code for extracting the original file was modified to extract a file which spans multiple 256 kB buffers. Class variables were added to the file reading class to allow the reader to know what kind of buffer it has. (With header, with header and trailer, with trailer, only trailer, or only file content). Each of these is possible depending on how the content and buffer boundaries overlap. This test currently passes for small files (everything fits in a 256 kB buffer). Tests with longer files require a different mechanism to create them. 

3. As an intermediate test we did some direct writing and reading from MHVTL with dd and with copying the MHVTL data/indx/meta files. Writing files directly with dd works but in the first attempt we must not have had the "tape" positioned to the correct place because we ended up with too few files. Copying in the data/indx/meta files from tape 7 to tape 6 and reading tape 6 back with DD gives the same results as reading tape 7 initially.

# Plan

1. Before moving on to larger files it makes sense to try something very "simple": Recreate a CTA tape with one file where CTA has only been used to label the tape. The single file will be placed on tape with the methods described in test 3. CTA metadata will be placed directly into the database and a modified version of `migration/gRPC/EosImportFiles.cpp` will be used to insert the correct file into CTA. 
   
   This is in progress and itself consists of several steps. Here's what's done/understood:

   * Making a file placeholder in EOS. The Castor migration code in CTA was repurposed to read a CSV file and make file entries in EOS which indicate that the file is on tape. The Castor migration works by reading SQL from Castor tables and writing it to temporary tables in the database, so we chose the CSV route instead. 
   * Reading/writing actual files with MHVTL is more or less understood from test 3 above. We just need to get the ordering exactly right
   * Putting the right info into the CTA database is the last step. By running a simple one-file archive and recall test, the CTA database format is well enough understood to fake out the CTA database. One field in the database was particularly troublesome to recreate, the checksum_blob which turns out to be a Google protobuf representation of an array of different kinds of checksums. Python code has been written to reproduce this.
   * Next step is either to manually do all three of things together with bare SQL or to take a slight detour to make a "migration container" with the required python code and libraries and the needed binaries. 

2. The next logical step is to test reading a variety of lengths of CPIO-wrapped files which fully exercise all the options of where the content ends. We'l explore whether the CASTOR code can be easily modified to write such files (requires keeping track of multiple buffers in a write session). If so, we will do that before proceeding to the next point.

3. A single CPIO-format file plus CERN tape style headers will be copied into the virtual tape using `dd`. CTA metadata and a placeholder EOS file will be made for the content in the CPIO file and the file will be read back successfully.

4. The CASTOR code will be modified to no longer expect the CASTOR/IBM headers and footers. #2 will be repeated in this mode

5. A multifile Enstore formatted "tape" will be copied into the MHVTL "tape". All metadata and placeholders will be created and all the files will be read back.