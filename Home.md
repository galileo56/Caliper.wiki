Status of Caliper:

* So far only cross sections are coded. To be done: fortran interface to create grids.
* Massive cross sections: fully coded for thrust and C-parameter in Q-scheme. Singular (SCET and bHQET) coded for E and P schemes as well. Thrust thoroughly checked against old code. C-parameter needs to be checked.
* Massive HJM cross sections: Non-singular fully coded. Singular coded, but needs to be checked.
* Massless cross section: only singular has been fully coded, and thoroughly checked for thrust and C-parameter. HJM has been coded as well, not sufficiently checked. Exact Non-Global-log integration at 3-loops needs to be implemented.
* Non-Singular massless: partially coded only.

Other things to be done:

* Comment the code thoroughly. Use some sort of doxygen.
* Prune old routines in which scales are set from the moment the object is created.
* Optional: compute the derivative of the cumulants (when scales are set to profiles).

The new code seems to be much faster than the old one, at least in the peak. Suspect this is caused by 3F2 implementation for small Q*tau, which uses a direct summation rather than the 2F1 integration.
 
