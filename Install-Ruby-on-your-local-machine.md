Below are the instructions for installing Ruby 2.2.2 on the following systems:
* [Windows](#windows)
* [Mac](#mac)
* [Linux](#linux)

##<a name="windows"></a>For Windows Users

1) Go to the Ruby Installer download page: http://rubyinstaller.org/downloads/

2) Download the "Ruby 2.2.x" installer (32-bit or 64-bit version)

3) Once you downloaded the file, open it to proceed to the installation.

4) When you reach the end of the installation, you're done! Ruby has been installed on your computer.

##<a name="mac"></a>For Mac Users

1) You will first follow instruction to first set up a software called 'Homebrew'. To do so, open the Terminal (you can find the Terminal application, in the 'Applications' folder, which you will find in your home directory)

2) Once the Terminal is open, copy paste this line, then press Enter:

`ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

3) Once the installation is completed, leave the Terminal open and type the following (one command line at the time):

`brew update`

`brew install rbenv ruby-build`

`echo 'eval "$(rbenv init -)"' >> ~/.bash_profile`

4) At this point we need to restart the Terminal: close the Terminal, then open it again.
5) We now need to set up Ruby. In the Terminal, type the following:

`rbenv install 2.2.2`

Ruby is being downloaded and installed on your Mac (it'll take a while)

6) Once the installation is all done, type the following:

`rbenv global 2.2.2`

7) ...and you're done! To check that Ruby has been installed on your Mac, you can type in the Terminal the following:

`ruby -v`

It'll show the Ruby version you just installed.

##<a name="linux"></a>For Linux Users

1) Open the Terminal

2) Follow the instructions on the 'Basic Github Checkout' section of this page: [https://github.com/sstephenson/rbenv#basic-github-checkout](https://github.com/sstephenson/rbenv#basic-github-checkout) including the optional 5th step.

3) Once you're done with the 5 steps described in 'Basic Github Checkout', type the following in the Terminal:

`rbenv install 2.2.2`

Ruby is being downloaded and installed on your computer (it'll take a while)

4) Once the installation is all done, type the following:

`rbenv global 2.2.2`

5) ...and you're done! To check that Ruby has been installed on your Mac, you can type in the Terminal the following:

`ruby -v`

It'll show the Ruby version you just installed.
