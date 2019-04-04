# Welcome to the CleanDir wiki!

## Preamble

This solution is published under the GNU General Public License v2.0 as at 20190403.

## Where Can I get the setup file rather than the source code?

Go to [the Download page of this Wiki for the pre-compiled version.](https://github.com/chribonn/DFGenerator/wiki/Donwload-the-compiled-version.)

##CleanDir

This utility will go through a log file you created using the command: **dir _[source path]_ /a:-D /s /B > _[filename.log]_** and will create in the same directory and output file (extension.log) will a list of REName instructions that will correct invalid file names and file paths that exist within your file structure.  

All comments in the log file reference back to the the input file thereby allowing you to trace the source of the change.

The the file path contained invalid characters, the utility will alert you that the location of the renamed file will be different from what it was originally (potentiality avoiding you having to look for it).

In order to be able to execute to log file it must be renamed to a batch file extension such as **.cmd** or **.bat**.

