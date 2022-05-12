# Introduction

![](images/media/image1.jpeg){width="2.861111111111111in" height="4.097222222222222in"}

The MoCap Toolbox is a Matlab® toolbox that contains functions for the analysis and visualization of motion capture data. It supports the generic .c3d file format, the .tsv data format produced by the Qualisys motion capture system, the .mat file format produced by the Qualisys motion capture system, the .bvh format, and the .wii format produced by the WiiDataCapture software (available at [[www.jyu.fi/music/coe/materials/mocaptoolbox]{.underline}](http://www.jyu.fi/music/coe/materials/mocaptoolbox)).

To use the toolbox, you need the Matlab software ([[www.mathworks.com]{.underline}](http://www.mathworks.com)). Before using it, the toolbox has to be added in the Matlab path variable. The toolbox should be compatible with most versions of Matlab and most platforms. The latest implementations and developments have been made on Matlab version 8.4 (R2014b) running on Macintosh OS X v10.10.

To use all the functions in the MoCap Toolbox, the following toolboxes must be included in Matlab\'s path:

Signal Processing Toolbox

FastICA Package, available at [[http://www.cis.hut.fi/projects/ica/fastica/]{.underline}](http://www.cis.hut.fi/projects/ica/fastica/) (for mcicaproj)

Periodicity Toolbox, available at [[http://eceserv0.ece.wisc.edu/\~sethares/downloadper.html]{.underline}](http://eceserv0.ece.wisc.edu/~sethares/downloadper.html) (for mcsethares)

For reading in .bvh files: [[http://staffwww.dcs.shef.ac.uk/people/N.Lawrence/mocap/]{.underline}](http://staffwww.dcs.shef.ac.uk/people/N.Lawrence/mocap/) (mocap and ndlutil toolboxes -- also the github versions work)

Register to the MoCap Toolbox mailing list: [[www.jyu.fi/music/coe/materials/mocaptoolbox]{.underline}](http://www.jyu.fi/music/coe/materials/mocaptoolbox)

to stay informed about new releases, bug reports, and bug fixes. It also serves as a general discussion board for users, so feel free to post anything motion capture- and toolbox-related that might be of interest to other users and developers. The email address to send messages to the list is [[mocaptoolbox\@freelists.org]{.underline}](mailto:mocaptoolbox@freelists.org) (requires registration to send).

The MoCap Toolbox comes with no warranty. It is free software, and you are welcome to redistribute it under certain conditions. See the file License.txt provided with the toolbox for details of GNU General Public License.
