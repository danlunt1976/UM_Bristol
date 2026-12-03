[Back to HadCM3 for CMIP7](HadCM3_CMIP7.md)

# This page documents setting up model runs of HadCM3B-ESM for CMIP7.

## HadCM3B-ESM

1. This fixes the ability to read in time-varying land ancillary files without double-expanding them to land points.
   
   The module for this bug:
   `/user/home/tw23150/mods/disturb_grid_fix.mf77`

   However, this only deals with time-varying land-use ancils, in another case where we need to have the land-use ancils 'configured', this causes a problem (noises over the land disturbing field). Fixing.
