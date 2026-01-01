<img align="right" src="images/media/image1.jpeg">

Copyright © Petri Toiviainen, Birgitta Burger, Martin Hartmann

2008-2025

University of Jyväskylä, Finland

This manual provides an introduction and a reference to the MoCap Toolbox, a Matlab® toolbox for the analysis and visualization of Motion Capture data. The toolbox is mainly aimed for the analysis of music-related movement, but might be useful in other areas of study as well. I wrote most of the toolbox and the manual during my sabbatical at the Center for Advanced Study in the Behavioral Sciences at Stanford University in 2007-8.

This manual requires that the user be familiar with the basic features of the Matlab software. Novices in this programming platform are advised to consult the cornucopia of Matlab tutorials available on the Internet. The reader should also be familiar with the basics of mechanics and calculus.

I would like to thank the [Academy of Finland](https://www.aka.fi/en/) and the [Center for Advanced Study in the Behavioral Sciences](https://casbs.stanford.edu/) at Stanford University for their support.

Stanford, June 1, 2008

Petri Toiviainen

# Introduction

The MoCap Toolbox is a Matlab® toolbox that contains functions for the analysis and visualization of motion capture data. It supports the generic .c3d file format, the .tsv data format produced by the Qualisys motion capture system, the .mat file format produced by the Qualisys motion capture system, the .bvh format, and the .wii format produced by the [WiiDataCapture](https://github.com/mocaptoolbox/WiiDataCapture) software.

To use the toolbox, you need the [Matlab](http://www.mathworks.com) software. Before using it, the toolbox has to be added in the Matlab path variable. The toolbox should be compatible with most versions of Matlab and most platforms. The latest implementations and developments have been made on Matlab version 8.4 (R2014b) running on Macintosh OS X v10.10.

To use all the functions in the MoCap Toolbox, the following toolboxes must be included in Matlab\'s path:

- [Signal Processing Toolbox](https://se.mathworks.com/products/signal.html)

- [FastICA](http://www.cis.hut.fi/projects/ica/fastica/) Package(for mcicaproj)

- [Periodicity Toolbox](http://eceserv0.ece.wisc.edu/~sethares/downloadper.html) (for mcsethares)

- For reading in .bvh files: [MATLAB Motion Capture Toolbox](http://inverseprobability.com/mocap/index.html) and [MATLAB Ndlutil Toolbox](https://github.com/lawrennd/ndlutil)

## Mailing List
Please register to the mailing list to stay informed about new releases, bug reports, and bug fixes. It also serves as a general discussion board for users, so feel free to post anything motion capture- and toolbox-related that might be of interest to other users and developers. 

[Subscribe to mailing list](https://www.freelists.org/list/mocaptoolbox)

You can also sign up to GitHub and participate in our [Discussions](https://github.com/mocaptoolbox/mocaptoolbox/discussions), report [issues](https://github.com/mocaptoolbox/mocaptoolbox/issues) and create [pull requests](https://github.com/mocaptoolbox/mocaptoolbox/pulls).

## Free software

The MoCap Toolbox comes with no warranty. It is free software, and you are welcome to redistribute it under certain conditions. See the file License.txt provided with the toolbox for details of GNU General Public License.

# Acknowledgments

Thanks to Dominique de Beul for the providing the bvh parser.

Thanks to JJ Loh for providing a faster version for reading in .c3d files.

Thanks to Kristian Nymoen for providing [extensions and alternative functions for the Mocap Toolbox](https://github.com/krisny/mct-extras).

Thanks to Roberto Rovegno for contributing to the mcwritetsv function.

Thanks to Erwin Schoonderwaldt for providing the function to read in .mat files (exported from QTM).

Thanks to Federico Visi for providing the mcpqom, mcplotpqom, and mcrepovizz functions and contributing to the mcsort function.

Thanks to Dominique de Beul, Michiel Demey, Frank Desmet, Tommi Himberg, Herbert Jäger, Alexander Refsum Jensenius, Juan Mendoza, Luiz Naveda, Kristian Nymoen, Erwin Schoonderwaldt, and [**@denidom**](https://github.com/deninom) for reporting bugs in the toolbox and suggesting improvements.
