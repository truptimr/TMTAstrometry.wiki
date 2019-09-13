## **Astrometry science cases**


**Absolute astrometry :** The determination of the science object positions in the sky coordinate system.

**Differential astrometry- Science Objects relative to each other :** The measurement of the separations of different science objects in the field relative to each other.

**Differential astrometry- Relative to field stars :** The measurement of the separations of different science objects in the field relative to other field objects.



## **Observation field**

**Science objects :** Objects of scientific interest.

**Reference objects :** Objects with known sky coordinates.

**Field objects :** Anything object in the science field for which we measure coordinates.

**NGS :** Natural Guide Star.

**R ref sci :** Distance between the science object and the reference object.

**R delta sci :** Relevant scale of the science object movement. This might be the size of the orbit of
 a star moving around the Galactic center, of a binary star orbit, or the distance over which an object moves in a straight(ish) line over all the epoch of a set of observations.
   

## **Global inputs**

**R_NGS  :** The average separations of the NGSs.

**R_ref :** The average separations of the reference objects.

**T :** Integration time.

**dt epoch :** Time since catalog reference epoch.

**Mag(vega) :** Star magnitude with respect to Vega

## **Engineering Inputs**
For more details on the Engineering and the other Input values, please refer to [1]. 

## **User Tips**
* *Differential astrometry- Relative to field stars* is implemented according to September 2019 version of the spreadsheet. *Differential astrometry- Science Objects relative to each other* and *Absolute Astrometry* are implemented as per 2014 version of the spreadsheet with calculations as described in [1].

* The 2014 version calculates variance in x, y coordinates and theta coordinates for one average SNR of the field. The 2019 calculates variances for depending on separate SNR for field stars , reference stars and NGS. In near future all calculations are expected to happen in 2019 format.

* *Magnitude field*, *Magnitude ref*, *Magnitude NGS*, *number of field stars*, *number of NGS stars* are not used of *Absolute Astrometry* and *Differential astrometry- Science Objects relative to each other*.

* Number of reference stars cannot be zero for *Differential astrometry- Relative to field stars*.

* *R delta sci* is not applicable to *Differential astrometry- Science Objects relative to each other*. *R sep* = *R ref sci* in [1] for *Absolute Astrometry*.

* *R ref sci* is not applicable to *Absolute Astrometry*. *R sep* = *R delta sci* in [1] for *Differential astrometry- Science Objects relative to each other*.

* The astrometric error budget functions use SNR in ref. 1. For magnitude vs astrometric precision plots we convert magnitude and exposure time to SNR.  The conversion of magnitude to SNR is done using [exposure time calculator](https://www.tmt.org/etc/iris). 

## Reference
[1] *M. Schock, B. Ellerbroek, et al.,"TMT Top Down Astrometry Error Budget", TMT internal report TMT.AOS.TEC.12.039.DRF03, Thirty Meter Telescope, 2014*

