# AGASC supplement

## Manually adding a bad star and promotion process

The manual process which can be found in earlier versions of this document
has been superseded by this process:

https://sot.github.io/agasc/supplement.html#bad-star-and-star-observation-updates

## Index of source identifiers in `bad` table in `agasc_supplement.h5`

The number in the list below is the `source` identifier value in the table

0. Identifier used in error for two stars that should have been 9.
1. [starcheck bad star list](https://github.com/sot/starcheck/blob/master/starcheck/data/agasc.bad)
2. GAIA high proper motion file `$SKA/analysis/gaia/agasc_gaia_xmatch_PM_gt_50mas.fits.gz`.
   See: [GAIA guide star crossmatch.ipynb](https://nbviewer.jupyter.org/url/cxc.cfa.harvard.edu/mta/ASPECT/ipynb/star_selection/gaia/GAIA%20guide%20star%20crossmatch.ipynb)
3. Bad star 839258056: tracked poorly / not at all in 22728.  See [StarWorkingGroupMeeting2019x08x28](https://occweb.cfa.harvard.edu/twiki/bin/view/Aspect/StarWorkingGroupMeeting2019x08x28).
4. Bad star 1200885016: average observed mag 10.7 from 60+ observations (e.g. 22687).
5. Bad star 613557312: This has failed 3/3 for acq, 2/2 for guide due to mag=5.5 (obsid 47858).
6. Bad star 798234344: Too bright in 47391 and 58063
7. Bad star 111028544: Not tracked at all in obsid 22500 not acquired in obsid 18609
8. Bad star 33690776: Not tracked at all in 4 ERs
9. Bad star added based on automated magnitude processing. Magnitude is a lower bound, set to MAXMAG.
10. Bad star added manually due to bad position (bad catalog position or high or missing proper motion)
11. Bad star added based on automated magnitude processing. Magnitude is an upper bound.
12. Bad star added based on automated magnitude processing. Magnitude set manually.
13. Bad star added based on automated magnitude processing.  Star shows variability not captured in VAR.
14. Bad star status and magnitude update added for star manually based on acquisition history.
15. Duplicate of another star in the AGASC. Action taken for this code depends on the situation.
16. Bad star added due to no color and associated mag uncertainty (ref. SS&AWG 2024x09x11)
17. Bad star added due to position within 60 ACA pixels of a bright (vmag < 2) star (ref. SS&AWG 2024x12x18)
