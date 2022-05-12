![](images/media/image1.jpeg){width="2.861111111111111in" height="4.097222222222222in"}
Copyright © Petri Toiviainen, Birgitta Burger, Martin Hartmann

2008-2022

University of Jyväskylä, Finland

This manual provides an introduction and a reference to the MoCap Toolbox, a Matlab® toolbox for the analysis and visualization of Motion Capture data. The toolbox is mainly aimed for the analysis of music-related movement, but might be useful in other areas of study as well. I wrote most of the toolbox and this manual during my sabbatical at the Center for Advanced Study in the Behavioral Sciences at Stanford University in 2007-8.

This manual requires that the user be familiar with the basic features of the Matlab software. Novices in this programming platform are advised to consult the cornucopia of Matlab tutorials available on the Internet. The reader should also be familiar with the basics of mechanics and calculus.

I would like to thank the [Academy of Finland](https://www.aka.fi/en/) and the [Center for Advanced Study in the Behavioral Sciences](https://casbs.stanford.edu/) at Stanford University for their support.

Stanford, June 1, 2008
Petri Toiviainen

## Acknowledgments

Thanks to Dominique de Beul for the providing the bvh parser.

Thanks to JJ Loh for providing a faster version for reading in .c3d files.

Thanks to Kristian Nymoen for providing [extensions and alternative functions for the Mocap Toolbox](https://github.com/krisny/mct-extras).

Thanks to Roberto Rovegno for contributing to the mcwritetsv function.

Thanks to Erwin Schoonderwaldt for providing the function to read in .mat files (exported from QTM).

Thanks to Federico Visi for providing the mcpqom, mcplotpqom, and mcrepovizz functions and contributing to the mcsort function.

Thanks to Dominique de Beul, Michiel Demey, Frank Desmet, Tommi Himberg, Herbert Jäger, Alexander Refsum Jensenius, Luiz Naveda, Kristian Nymoen, and Erwin Schoonderwaldt for reporting bugs in the toolbox and suggesting improvements.
