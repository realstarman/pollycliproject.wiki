**Welcome to the pollycliproject wiki!**


# Description
A command line script for MacOS that calls Amazon Polly and plays the resulting mp3 file .
By default, the mp3 file is deleted after playback.

# Purpose
The script enables the user to try out polly functionality and listen to the result without knowing a lot about the parameters. The user can learn about advanced parameters gradually

# Installation
_Requires properly setup AWS CLI_
_Go to_ [https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html)
_for instructions on how to set this up_

1. Download polly.sh and put it into your path
1. cd to the location of the script and make it executable (chmod +x ./polly.sh)
1. Optional: Create an allias „polly“ for „polly.sh“  - e.g. in .bash_profile, add a line 
1.     alias polly='polly.sh'
1. Create or appoint a directory for you temp speech file and choose a name. Then set the variable „pollyfile“ in polly.sh
1. Run polly.sh „Hello World“ and have fun!


# Usage
usage: polly <text>
      where text is a string that is parsed and then spoken
usage: polly -i inputfile -t texttype -v voice -l language -k -d
      where inputfile contains the text texttype
            texttype (text/ssml) specifies text (default) vs ssml
            voice specifies the voice
            engine specifies the engine (standard/neural)
            language specifies the engine 
            e.g. de-DE, en-US, en-GB or simplified en, de, in, au
            -k specifies to keep the speech file
            -d prodcues debugging output'



# Other operating systems
For operating systems supporting bash, the only difference is the utility that play the file. Replace apply with the preferred playback utility

# License
MIT License

Copyright (c) [year] [fullname]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


