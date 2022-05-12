mc2frontal

synopsis

Rotates MoCap data to have a frontal view with respect to a pair of markers.

syntax

d2 = mc2frontal(d, m1, m2);

d2 = mc2frontal(d, m1, m2, method);

input parameters

d: MoCap data structure or data matrix

m1, m2: numbers of the markers that define the frontal plane

method: rotation method, possible values:

> \'mean\' (default) rotates data in all frames with the same angle to have a frontal view with respect to the mean locations of markers m1 and m2
>
> \'frame\' rotates each frame separately to have a frontal view with respect to the instantaneous locations of markers m1 and m2; with this method, each individual frame is centered as well

output

d2: MoCap data structure or data matrix

examples

d2 = mc2frontal(d, 3, 7);

d2 = mc2frontal(d, 3, 7, \'frame\');![](images/media/image55.png){width="1.1805555555555556in" height="2.0140277777777778in"}

comments

The frontal plane is defined by the temporal mean

of markers m1 and m2.

mc2frontal(d, 1, 2) would rotate to that view:

see also

mcrotate