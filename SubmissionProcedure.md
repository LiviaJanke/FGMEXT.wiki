# CSA/CAA Submission Procedure
Files to be submitted are `.cef` files in the `./submission` folder.  

Example below for the case of a **submission date** 20250613 with **version number** 01 for that day 
```
cd ./submission
find . -name "*.cef" -exec /Users/cmcarr/_cefmdd_v1/cefmdd_v1 -i /Users/cmcarr/_cefmdd_v1/headers -i /Users/cmcarr/_cefmdd_v1/headers/fgm  -f {} \;
gzip *
md5 *
touch CAA_FGM_EXTM_20250613_01.lis then edit locally to add
5609387d9df526862e39242d268fe492, C1_CP_FGM_EXTM__20010324_232602_20010325_134631_V01.cef.gz, /caa/dropzone/FGM/CEF/
343374e3fe18ea2cdc7c4ab56d8c21b3, C1_CP_FGM_EXTM__20010329_141937_20010330_130448_V01.cef.gz, /caa/dropzone/FGM/CEF/
deabce4a6cc6f0ba62a4cacc851ae48e, C4_CP_FGM_EXTM__20010324_232602_20010325_221254_V01.cef.gz, /caa/dropzone/FGM/CEF/
scp * embarr.sp.ph.ic.ac.uk:/home/cmcarr/tmp
mv * ../submitted
ssh embarr.sp.ph.ic.ac.uk
cd tmp
sftp fgm@caa.esac.esa.int
cd CEF
put *.gz
cd ../LISTING
put *.lis 
``` 
