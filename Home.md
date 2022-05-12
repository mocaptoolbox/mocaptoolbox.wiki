# MoCap Toolbox Manual

Copyright © Petri Toiviainen

Birgitta Burger

2008-2016

University of Jyväskylä, Finland

(vers. 29 Jan 2016)

# Table of Contents

![](images/media/image1.jpeg){width="2.861111111111111in" height="4.097222222222222in"}

Foreword [5](#foreword)

Acknowledgments 5

Release Notes [7](#release-notes)

Version 1.6 7

New functions [7](#new-functions)

Introduction [8](#introduction)

General [11](#general)

Functions 12

Data Structures 16

Parameter structures 17

Add-ons and extensions 18

Periodic quantity of motion [18](#periodic-quantity-of-motion)

Realtime streaming of mocap data [18](#realtime-streaming-of-mocap-data)

Examples [20](#examples)

Reading, Editing, and Visualizing MoCap Data (mcdemo1) 21

Transforming MoCap data (mcdemo2) 31

Kinematic analysis (mcdemo3) 35

Time-series analysis (mcdemo4) 41

Kinetic analysis (mcdemo5) 44

Creating animations (mcdemo6 - mcdemo9) 50

Basics (mcdemo6) [50](#basics-mcdemo6)

Merging data for animations (mcdemo7) [51](#merging-data-for-animations-mcdemo7)

Colored animations (mcdemo8) [52](#colored-animations-mcdemo8)

Perspective Projection (mcdemo9) [54](#perspective-projection-mcdemo9)

Principal Components Analysis (mcdemo10) 56

Analyzing Wii data (mcdemo11) 58

Data and Parameter Structure Reference [62](#data-and-parameter-structure-reference)

MoCap data structure 63

norm data structure 64

segm data structure 65

m2jpar parameter structure 66

j2spar parameter structure 67

animpar parameter structure 68

Function Reference [70](#function-reference)

mc2frontal 71

mcaddframes 72

mcanimate 73

mcbandpass 74

mcboundrect 75

mcc3d2tsv 76

mccenter 77

mccomplexity 78

mcconcatenate 79

mccreateconnmatrix 80

mccumdist 81

mccut 82

mcdecompose 83

mceigenmovement 84

mcfillgaps 85

mcfilteremg 86

mcfluidity 87

mcgetmarker 88

mcgetmarkername 89

mcgetsegmpar 90

mchilbert 91

mchilberthuang 92

mcicaproj 93

mcinitanimpar 94

mcinitj2spar 96

mcinitm2jpar 97

mcinitstruct 98

mcj2s 100

mckinenergy 101

mckurtosis 102

mcm2j 103

mcmarkerdist 104

mcmean 105

mcmerge 106

mcmissing 107

mcmocapgram 108

mcnorm 109

mcpcaproj 110

mcperiod 111

mcplotframe 112

mcplotphaseplane 113

mcplottimeseries 114

mcpotenergy 116

mcread 117

mcreademg 118

mcreorderdims 119

mcrepovizz 120

mcresample 121

mcreverse 122

mcrotate 123

mcrotationrange 124

mcs2j 125

mcs2posture 126

mcsegmangle 127

mcsethares 128

mcsetlength 129

mcsetmarker 130

mcsimmat 131

mcskewness 132

mcsmoothen 133

mcsort 134

mcspectrum 135

mcstatmoments 136

mcstd 137

mctimeder 138

mctimeintegr 140

mctranslate 141

mctrim 142

mcvar 143

mcvect2grid 144

mcwindow 145

mcwritetsv 146

# Foreword

This manual provides an introduction and a reference to the MoCap Toolbox, a Matlab® toolbox for the analysis and visualization of Motion Capture data. The toolbox is mainly aimed for the analysis of music-related movement, but might be useful in other areas of study as well. I wrote most of the toolbox and this manual during my sabbatical at the Center for Advanced Study in the Behavioral Sciences at Stanford University in 2007-8.

This manual requires that the user be familiar with the basic features of the Matlab software. Novices in this programming platform are advised to consult the cornucopia of Matlab tutorials available on the Internet. The reader should also be familiar with the basics of mechanics and calculus.

I would like to thank the Academy of Finland and the Center for Advanced Study in the Behavioral Sciences at Stanford University for their support.

Stanford, June 1, 2008

Petri Toiviainen

## Acknowledgments

Thanks to Dominique de Beul for the providing the bvh parser.

Thanks to JJ Loh for providing a faster version for reading in .c3d files.

Thanks to Kristian Nymoen for providing the function mcmocapgram and the real-time streaming.

Thanks to Roberto Rovegno for contributing to the mcwritetsv function.

Thanks to Erwin Schoonderwaldt for providing the function to read in .mat files (exported from QTM).

Thanks to Federico Visi for providing the mcpqom, mcplotpqom, and mcrepovizz functions and contributing to the mcsort function.

Thanks to Dominique de Beul, Michiel Demey, Frank Desmet, Tommi Himberg, Herbert Jäger, Alexander Refsum Jensenius, Luiz Naveda, Kristian Nymoen, and Erwin Schoonderwaldt for reporting bugs in the toolbox and suggesting improvements.

# Release Notes

For new features and bug fixes done in previous versions, please refer to the releasenotes_v1.6.txt included in the toolbox release.

## Version 1.6

### New functions

mc:

**Bug fixes**

mcfillgaps: doesn[']{dir="rtl"}t crash if only one frame needs to be filled

mc2frontal: returns rotation angles (theta) per frame as well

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

# General

![](images/media/image1.jpeg){width="2.861111111111111in" height="4.097222222222222in"}

## Functions

The MoCap Toolbox contains 64 functions for the analysis and visualization of motion capture data. The functions can be divided into nine categories:

-   Data input and edit functions

-   Coordinate transformation functions

-   Coordinate system conversion functions

-   Kinematic analysis functions

-   Kinetic analysis functions

-   Time-series analysis functions

-   Visualization functions

-   Projection functions

-   Other functions

The following table provides an overview of the functions available in the MoCap Toolbox. Detailed descriptions of each function are provided in the Chapter [*[Function Reference]{.underline}*](\l).

  ------------------------------ -------------------------- -----------------------------------------------------------------------------------
                                 **Function**               **Synopsis**

  INPUT & EDIT                   [mcread](\l)               read MoCap data files

                                 [mcreademg](\l)            read emg files in tsv format

                                 [mcmissing](\l)            report missing frames and markers

                                 [mctrim](\l)               extract a temporal segment from MoCap data

                                 [mccut](\l)                cut two MoCap structures to the length of the shorter one

                                 mcaddframes                duplicate frames

                                 mcsetlength                set MoCap data to the length given

                                 [mcsmoothen](\l)           smoothen MoCap data

                                 [mcmerge](\l)              merge two MoCap data structures

                                 mcsort                     sorts MoCap data according to marker names

                                 [mcgetmarker](\l)          extract a subset of markers from MoCap data

                                 [mcsetmarker](\l)          replace a subset of markers

                                 [mcconcatenate](\l)        concatenate markers from different MoCap or norm data structure

                                 [mcgetmarkername](\l)      get names of markers from MoCap data

                                 [mcfillgaps](\l)           fill missing data

                                 [mcinitstruct](\l)         initialize MoCap or norm data structure

                                 [mcreorderdims](\l)        reorder the Euclidean dimensions in the MoCap data

                                 mcreverse                  reverse dimensions of MoCap data

                                 mcresample                 resample MoCap data

                                 mcrepovizz                 export MoCap structure as repoVizz files

                                 [mcc3d2tsv](\l)            convert a c3d file into a tsv file

                                 [mcwritetsv](\l)           save MoCap structure as tsv file

  COORDINATE TRANSFORMATION      [mccenter](\l)             center MoCap data to have a mean of \[0 0 0\]

                                 [mctranslate](\l)          translate MoCap data

                                 [mcrotate](\l)             rotate MoCap data

                                 [mc2frontal](\l)           rotate MoCap data to have a frontal view with respect to a pair of markers

                                 [mcvect2grid](\l)          convert a MoCap structure vector to a MoCap structure with three orthogonal views

  COORDINATE SYSTEM CONVERSION   [mcinitm2jpar](\l)         initialize parameters for marker-to-joint mapping

                                 [mcm2j](\l)                perform a marker-to-joint mapping

                                 [mcinitj2spar](\l)         initialize parameters for joint-to-segment mapping

                                 [mcj2s](\l)                perform a joint-to-segment mapping

                                 [mcs2j](\l)                perform a segment-to-joint mapping

                                 [mcs2posture](\l)          create a posture representation form segm data

  KINEMATIC ANALYSIS             [mcnorm](\l)               calculate the norms of Euclidean MoCap data

                                 [mctimeder](\l)            estimate time derivatives of MoCap data

                                 [mctimeintegr](\l)         estimate time integrals of MoCap data

                                 [mccumdist](\l)            calculate the cumulative distance traveled by each marker

                                 [mcmarkerdist](\l)         calculate the distance of a marker pair

                                 [mcboundrect](\l)          calculate the bounding rectangle

                                 mccomplexity               calculate the complexity of movement

                                 mcfluidity                 calculate the fluidity/circularity of MoCap data

                                 mcrotationrange            calculates rotation range between two markers

                                 [mcsegmangle](\l)          calculate the angles between two markers

                                 [mcperiod](\l)             estimate period of MoCap data

                                 [mcdecompose](\l)          decompose kinematic variable into tangential and normal components

                                 [mcspectrum](\l)           calculate amplitude spectrum of MoCap data

  KINETIC ANALYSIS               [mcgetsegmpar](\l)         return segment parameters of a body model

                                 [mckinenergy](\l)          estimate instantaneous kinetic energy of the body

                                 [mcpotenergy](\l)          estimate instantaneous potential energy of the body

  TIME-SERIES ANALYSIS           [mcmean](\l)               calculate mean of MoCap data

                                 [mcstd](\l)                calculate std of MoCap data

                                 [mcvar](\l)                calculate variance of MoCap data

                                 [mcskewness](\l)           calculate skewness of MoCap data

                                 [mckurtosis](\l)           calculate kurtosis of MoCap data

                                 [mcstatmoments](\l)        calculate first four statistical moments

                                 [mcwindow](\l)             perform windowed time-series analysis

  VISUALIZATION                  [mcplottimeseries](\l)     plot time series data

                                 [mcplotphaseplane](\l)     create phase plane plot

                                 [mcinitanimpar](\l)        initialize animation parameters

                                 [mccreateconnmatrix](\l)   create connection matrix for plotting and animations

                                 [mcplotframe](\l)          plot frames from MoCap data

                                 [mcanimate](\l)            make an animation

                                 [mcsimmat](\l)             calculate similarity matrix

                                 [mcmocapgram](\l)          plot mocapgram

  PROJECTION                     [mcpcaproj](\l)            perform a PCA on MoCap data

                                 [mcicaproj](\l)            perform an ICA on MoCap data

                                 [mcsethares](\l)           perform either an m-best or a small-to-large Sethares transform

                                 [mceigenmovement](\l)      generate eigenmovements from PCA

  OTHER                          [mcbandpass](\l)           band pass filter MoCap data

                                 [mchilbert](\l)            perform a Hilbert transform

                                 [mchilberthuang](\l)       perform a Hilbert-Huang transform

                                 [mcfilteremg](\l)          filter emg data
  ------------------------------ -------------------------- -----------------------------------------------------------------------------------

## Data Structures

The MoCap Toolbox uses three kinds of data structures: the *MoCap data structure*, the *norm data structure* and the *segm data structure*. An instance of a *MoCap data structure* is created by the function mcread, when motion capture data is read from a file to the workspace. The *MoCap data structure* contains the recorded locations of the markers as well as some basic information, such as the name of the file from which the data were read, the number of frames in the data, the number of cameras used in the capture session, the number of markers in the data, the sampling frequency, or frame rate, of the data, the names of the markers. The .data field of the *MoCap data structure* is a matrix containing the locations of the markers. It has three columns for each marker, corresponding to the two horizontal dimensions (1st and 2nd column) and the vertical dimension (3rd column). For instance, column 1 contains the x coordinates of marker 1, column 2 contains the y coordinates of marker 1, column 3 contains the z (vertical) coordinates of marker 1, column 4 contains the x coordinates of marker 2 etc. Each row in the matrix corresponds to a frame. Additionally, the *MoCap data structure* contains a field that indicates the order of time differentiation of the data, with zero corresponding to location, one to velocity, two to acceleration etc. The value of this field is changed by the functions mctimeder and mctimeintegr that perform temporal derivation and integration, respectively. Finally, the *MoCap data structure* contains fields that can hold data captured from analog devices, such as EEG, GSR, etc.

An instance of a *MoCap data structure* is also created when the function mcm2j is called. This function performs a transformation from a marker representation to a joint. While these two representations use the same data structure, they are conceptually different in the sense that the marker representation is related to actual marker locations, whereas the joint representation is related to locations derived from marker locations. This representation is helpful when we wish to calculate the location of a body part where it is impossible to attach a marker. For instance the midpoint of a joint can be derived as the centroid of four markers located around the joint.

The *norm data structure*, created by the function mcnorm, is similar to the *MoCap data structure*, except that its .data field contains only one column per marker. This column holds the Euclidean norm of the vector data from which it was derived. If, for instance, the function mcnorm is applied to velocity data, the resulting *norm data structure* holds the magnitudes of velocities, or speeds, of each marker.

While the *MoCap* and *norm data structures* are related to points in space (markers or joints), the *segm data structure* contains data about segments of the body. The function mcj2s, which carries out a transformation from a joint representation to a segment representation, produces as output an instance of the *segm data structure*. The *segm data structure* contains most of the fields of the *MoCap data structure*. The .data field of the *MoCap data structure* is however replaced by a few other fields. The .parent field contains information about the kinematic chains of the body, in other words, how the joints are connected to each others to form segments, and how these segments are connected to each other. The location and orientation of the center of the body (the root) is contained in the fields .roottrans and .rootrot. The .segm field contains several subfields that store the orientation of the body segments in various forms. The .eucl subfield contains for each segment the euclidean vector pointing from proximal to distal joint of the segment. The .r subfield contains the length of each segment. The .quat subfield contains the rotation of each segment as a quaternion representation (to learn about the use of quaternions to represent 3D rotations, see for instance [[http://en.wikipedia.org/wiki/Quaternion]{.underline}](http://en.wikipedia.org/wiki/Quaternion)). Finally, the .angle subfield holds the angle between each segment and its proximal segment.

A more detailed description of the data structures used in the MoCap Toolbox can be found in the Chapter [*[Data and Parameter Structure Reference]{.underline}*](\l).

## Parameter structures

To facilitate the converting between different representations (marker, joint, and segment) and the producing of certain visualizations, the MoCap Toolbox uses three different parameter structures: the *m2jpar*, *j2spar*, and *animpar structures*.

The *m2jpar structure* is used by the function mcm2j and contains information needed to carry out a transformation from a marker representation to a joint representation. Among other things, it contains a field that holds, for each joint, the numbers of the markers whose centroid defines the location of that joint.

The *j2spar structure* is used by the function mcj2s and contains information needed to carry out a transformation from a joint representation to a segment representation. Among other things, it contains the number of the joint that is the center (root) of the body. It also contains the numbers of three joints that define the frontal plane of the body. Finally, it contains a vector that indicates the parent segment (the segment proximal in the kinematic chain) for each segment and a cell array with the segment names.

The *animpar structure* is used by the functions mcplotframe and mcanimate, and holds information needed to create frame plots and animations. These include, for both frame plots and animation, the limits of the plotted area, screen size, viewing angle, plotting colors, marker size, line widths, and connections between markers. Additionally, the structure holds the possibility to plot traces and the frames per second used when creating animations.

A more detailed description of the parameter structures used in the MoCap Toolbox can be found in the Chapter [*[Data and Parameter Structure Reference]{.underline}*](\l)

## Add-ons and extensions

### Periodic quantity of motion

Functions that estimate and plot the periodic quantity of motion have been implemented by Federico Visi and Rodrigo Schramm. These functions can be downloaded from the mocap toolbox download page, section "Extensions". To use the function, download the zip-folder and extract it either to the toolbox folder or to another folder that your Matlab distribution can access. A demo explaining the use of the functions is included in the package. For more information and support please contact [[Federico]{.underline}](mailto:federico.visi@plymouth.ac.uk?subject=) or [[Rodrigo]{.underline}](mailto:rodrigo.schramm@gmail.com?subject=) and have a look at the following publication:

Visi, Federico, Schramm, Rodrigo and Miranda, Eduardo. Gesture in Performance with Traditional Musical Instruments and Electronics: Use of Embodied Music Cognition and Multimodal Motion Capture to Design Gestural Mapping Strategies. Proceedings of the International Workshop on Movement and Computing. MOCO \'14, p. 100-105, ACM, Paris, 2014.

### Realtime streaming of mocap data

A solution for realtime streaming of mocap data from the mocap toolbox has been implemented by Kristian Nymoen. It allows playback of synchronized sound and motion capture data, as well as looping, scrubbing, etc. You can visualise the data in 3D while interacting with the visualisation.

The visualisation and GUI is implemented in Max 6, and a standalone application for Mac is also included (meaning that it is not necessary to have Max installed). The files can be downloaded from [[http://www.fourms.uio.no/software/mcrtanimate/]{.underline}](http://www.fourms.uio.no/software/mcrtanimate/).

If somebody wants to have this running on Windows, it should work in theory, but you will have to have Max installed, and download the necessary dependencies (listed in the readme file).

The implementation requires the Instrument Control Toolbox for Matlab ([http://www.mathworks.se/products/instrument/](http://livepage.apple.com/)). A workaround without this Toolbox is under development and will be provided soon.

This is still a prototype implementation, so please provide feedback (suggestions, new features, \...) to [[Kristian]{.underline}](mailto:kristian.nymoen@imv.uio.no?subject=).
