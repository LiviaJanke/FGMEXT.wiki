# CSA/CAA Submission Procedure
Files to be submitted are `.cef` files in the `./submission` folder.  

Example below for the case of a **submission date** 20250613 with **version number** 01 for that day 
```
cd ./submission
mkdir EXTM_20250613_01
mv *.cef EXTM_20250613_01
tar -cavf EXTM_20250613_01.tar.gz EXTM_20250613_01
md5 EXTM_20250613_01.tar.gz
touch CAA_FGM_EXTM_20250613_01.lis
vi CAA_FGM_EXTM_20250613_01.lis
o
ARCHIVE, f1429e9a5930a23a5a9f8431dc4c2728, EXTM_20250613_01.tar.gz, /caa/dropzone/FGM/CEF/EXTM_20250613_01
ESC :wq
rm -rf EXTM_20250613_01
scp * embarr.sp.ph.ic.ac.uk:/home/cmcarr/tmp
mv * ../submitted
ssh embarr.sp.ph.ic.ac.uk
cd tmp
sftp fgm@caa.esac.esa.int
cd CEF
put EXTM_20250613_01.tar.gz
cd ../LISTING
put CAA_FGM_EXTM_20250613_01.lis 
``` 
