# SeedStrip wiki!

This will be a walkthrough of the tools I have used to take apart a crash from an application like a PDF Reader. I am posting my custom scripts for public download. At this point in time, I have uploaded 3 scripts I use often.

These scripts are Windows based since my fuzzing targets are mostly Windows Applications at this point or the OS itself. The SeedStrip Script will work on Mac or Linux as well. 

* **Run.bat**              - This uses CDB.exe to automate the use of Windbg and saves output to file
* **SeedStrip.pl/exe**     - Compares Seed files and pulls out "Single" byte changes into new seed files
* **Search.pl/exe**        - Searches the Dump file produced from Run.bat, helps speed up the bug search

![010 Seed Compare](https://github.com/jstigerwalt/SeedStrip/blob/master/img/010-compare.jpg)
![Seed Files](https://github.com/jstigerwalt/SeedStrip/blob/master/img/SeedFiles.jpg)
![MuPDF Windbg](https://github.com/jstigerwalt/SeedStrip/blob/master/img/Windgb-MuPDF.jpg)
![MuPDF Crash Windbg](https://github.com/jstigerwalt/SeedStrip/blob/master/img/AV-MuPDF.jpg)
&nbsp;Here we talk about Run.bat and what it does&nbsp;
![run.bat Example](https://github.com/jstigerwalt/SeedStrip/blob/master/img/run.bat-example.jpg)
&nbsp;&nbsp;Here we go over the output dump file and showing a crash example&nbsp;
![Run.bat Output Dump](https://github.com/jstigerwalt/SeedStrip/blob/master/img/output-dump.jpg)


