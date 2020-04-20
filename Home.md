# SeedStrip wiki!

This will be a walkthrough of the tools I have used to take apart a crash from an application like a PDF Reader. I am posting my custom scripts for public download. At this point in time, I have uploaded 3 scripts I use often.

These scripts are Windows based since my fuzzing targets are mostly Windows Applications at this point or the OS itself. The SeedStrip Script will work on Mac or Linux as well. 

* **Run.bat**              - This uses CDB.exe to automate the use of Windbg and saves output to file
* **SeedStrip.pl/exe**     - Compares Seed files and pulls out "Single" byte changes into new seed files
* **Search.pl/exe**        - Searches the Dump file produced from Run.bat, helps speed up the bug search


In the example shown below are seed files that currently crash MuPDF Reader. These are crash files that were found using various methods of fuzzing. Usually I have a bunch of crash files that I will work with at one time. The types of crashes vary from First Chance Access Violations, to full blown crashes (2nd Chance), to CPP crashes with Kernel32.


![Seed Files](https://github.com/jstigerwalt/SeedStrip/blob/master/img/SeedFiles.jpg)


The goal was to make this process faster in discovering exploitable bugs in crash files by splitting seeds and automating Windbg to produce a dump file of all the output from CDB.exe. Shown below we will see MuPDF Reader being loaded into Windbg with a seed file that produces a access violation. 


![MuPDF Windbg](https://github.com/jstigerwalt/SeedStrip/blob/master/img/Windgb-MuPDF.jpg)


As we see below we have a Access Violation using a PDF crash file with the MuPDF Application. Next we are going to automate running all of the seed crash files using CDB.exe with a batch file that I have made. 


![MuPDF Crash Windbg](https://github.com/jstigerwalt/SeedStrip/blob/master/img/AV-MuPDF.jpg)


The batch file is labeled "run.bat", the batch file has a sleep command and calls "CDB.exe" with the application of your choosing along with Seed files. We will need to choose an output location for the dump file as well. The batch file will call each seed file in the directory we choose and execute the application we used on the command line with that seed file saving the output to output.dmp or a file name of your choosing.


![run.bat Example](https://github.com/jstigerwalt/SeedStrip/blob/master/img/run.bat-example.jpg)


As we see below we now have the dump file and the batch file saved the output for us to use. I am just showing the same access violation as shown above for reference. We had over 10+ pdf files, so if each file was a crash we should see about 10+ crash logs stored in the output dump file.


![Run.bat Output Dump](https://github.com/jstigerwalt/SeedStrip/blob/master/img/output-dump.jpg)


Since we have multiple crashes, now I will usually move onto determining where in the crash file the crash is occurring and can I control the crash. My goal is to build an exploit and publish my work. I know others just submit crashes and stop here. I will just pick a crash that looks exploitable, this can be determined many different ways.



Moving on we know there is usually more than one change in the crash file at this time from the fuzzer so we need to determine whats making this crash. We could reverse the program with the seed file as input and try to determine if we can find where the crash is coming from or we can try from the crash file itself. Both methods work well, I seem to have better luck with the crash file method which is what we will use here.

![010 Seed Compare](https://github.com/jstigerwalt/SeedStrip/blob/master/img/010-compare.jpg)


As shown above I am usually given a file with many changes from my original seed file that I submitted. I am using 010 Editor which works great for file comparing. As shown above we see there are many differences shown in 010 Editor when comparing the original seed file to the crash seed file. 

I needed a way to speed up the single byte difference testing. This is where SeedStrip came into play. The script will take 2 files (Original Seed and Crash Seed) and compare them, once the compare values are saved we extract each change into a new seed file looking for the original crash or a different crash. Using this method I have found 100's if not 1000's of crashes this way.


![SeedStrip Example](https://github.com/jstigerwalt/SeedStrip/blob/master/img/SeedStrip-Example1.jpg)


Above we can see SeedStrip needs to take multiple options. These are listed on the Github code page or check out the SeedStrip wiki page for details on this. We enter the corpus file (original seed file) and the crash file, along with output directory and output extension. Just a side not the 2 files should be the same length or there could be cutoffs, so if they are not you will need to pad them. 


Once we have the correct parameters we can see the SeedStrip output for each change a seed file is created. The file naming is the byte offset+random number plus your extension.



![SeedStrip Program Output](https://github.com/jstigerwalt/SeedStrip/blob/master/img/SeedStrip-Output.jpg)


Once we have the generated seed files, I usually start with the lowest offset and work my way up. Below we can see 010 Editor showing the differences in the original seed file compared to the generated one. 


![SeedStrip 010 Compare Seed Files](https://github.com/jstigerwalt/SeedStrip/blob/master/img/SeedStrip-010-Compare.jpg)


At this point we can now run all of the seed files through the "run.bat" which will produce an output dump using CDB. Once this is done we can move onto using the search script to pull out text and make our job easy looking for specific crashes. 

