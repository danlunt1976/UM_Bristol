[Back to HadCM3 for CMIP7](HadCM3_CMIP7.md)

# This page documents setting up model runs of HadCM3B-ESM for CMIP7.
# HadCM3B-ESM Run Setup Instructions

## Overview

These notes are intended to be converted into GitHub Pages documentation.

Take the initial run of Paul's test spin-up, **xqifw**, as the baseline. Runs were developed on BC5. Other platforms may require path and configuration changes.

The jobs below build incrementally. The first two jobs are designed to perform a new spin-up if different initial conditions are used.

### Concentration-driven experiments

#### xpzaa / xpzab

Spin-up and control runs in CO₂ concentration-driven mode.

- **xpzaa**: new spin-up to rapidly equilibrate vegetation.
- **xpzab**: control configuration, essentially returning to the xqifw setup.

#### xpzac–xpzaf

Sensitivity experiments in CO₂ concentration-driven mode.

##### xpzac: 1% COU

Fully coupled experiment.

Atmosphere, ocean and carbon cycle all experience increasing CO₂.

##### xpzad: 1% BGC

Biogeochemically coupled experiment.

- Carbon cycle experiences increasing CO₂.
- Radiation scheme sees fixed 280 ppm CO₂.

##### xpzae: 1% RAD

Radiatively coupled experiment.

- Radiation scheme experiences increasing CO₂.
- Carbon cycle sees fixed CO₂.

These follow the standard C4MIP feedback experiment design:

- Jones et al. (2016): https://gmd.copernicus.org/articles/9/2853/2016/
- Arora et al. (2013): https://journals.ametsoc.org/view/journals/clim/26/15/jcli-d-12-00494.1.xml
- Arora et al. (2020): https://bg.copernicus.org/articles/17/4173/2020/

The figures from Arora (2020) provide useful benchmarks for comparison.

##### xpzaf: 4×CO₂

Used to estimate climate sensitivity.

Although less commonly used for carbon-cycle analysis, this experiment is useful for assessing vegetation responses to strong climate change, including potential Amazon dieback.

### Emissions-driven experiments

#### xpzag–xpzaj

These experiments use interactive atmospheric CO₂.

Key requirements:

- Enable CO₂ as an atmospheric tracer.
- Pass atmospheric CO₂ concentration to the ocean model.
- Pass ocean CO₂ fluxes back to the atmosphere.

##### xpzag: Control

No prescribed emissions.

CO₂ should remain approximately constant apart from seasonal and longer-term variability.

##### xpzah: Flat-10

Constant emissions of:

- 10 PgC yr⁻¹
- (equivalent to 10 GtC yr⁻¹)

Run for several hundred years.

##### xpzai: ZEC

Zero Emissions Commitment experiment.

Emissions cease after a specified branching date.

##### xpzaj: CDR

Carbon Dioxide Removal experiment.

Emissions become negative after branching from the Flat-10 experiment.

##### xpzak

Historical and/or future scenario simulation.

Potential additions:

- CH₄
- N₂O
- ozone
- aerosols
- volcanic forcing
- solar forcing
- land-use change

### Paleo experiments

#### xpzal / xpzam

Candidate palaeoclimate testbeds.

Time periods to be confirmed.

---

# Job-by-job Instructions

## xpzaa: Spin-up, Equilibrium TRIFFID

Duration:

- 40 years
- 8 × 5-year TRIFFID periods

Copy from:

- xqifw

Can start from any dump.

### Required modifications

#### Add MOD

```
/user/home/tw23150/mods/gath_fld_co2.mf77
```

Required to handle CO₂ passing when gather-field diagnostics use a different grid.

#### Remove MOD

```
$PV_UPDATES/znamelist_hadcm3m21_land_cc.mod
```

#### Remove local post-processing script

```
~ggpjv/scripts/land_cc
```

### Atmosphere tracer settings

Enable:

```
Atmosphere → Model Configuration → Tracers
```

Select:

- ozone tracer

Also select:

```
1A > Atmospheric tracer advection included
```

Leave experimental theta-l and qt advection disabled.

### TRIFFID equilibrium mode

- Phenology enabled
- 1-day phenology period
- TRIFFID equilibrium mode
- 1800-day TRIFFID period (5 years)

Land-use file:

```
qrfrac.disturb.H3Bris.anc
```

Recommended diagnostics:

- vegetation diagnostics
- TTRIFFID instantaneous output every 86400 timesteps

### CO₂ settings

Atmospheric CO₂:

```
4.25418e-04
```

Equivalent to:

```
280 ppm
```

Ocean carbon cycle should also be set to:

```
280 ppm
```

Consistency between atmosphere and ocean settings is not checked automatically.

### Notes

- No ocean changes required relative to xqifw.
- Some STASH changes are needed for CO₂ coupling, documented under xpzag.

---

## xpzab: Dynamic TRIFFID Spin-up

Duration:

- 200 years

Copy from:

- xpzaa

Changes:

- Switch to dynamic TRIFFID
- TRIFFID period = 10 days
- TTRIFFID profile = 480 timesteps

After completion verify:

- vegetation fractions
- carbon stores
- ocean fluxes

have reached steady state.

This run should then continue as the control simulation and branching point for subsequent experiments.

---

## xpzac: 1% COU

### Additional MODs

```
/user/home/tw23150/Mods/hadcm3lc/print_co2.mf77
```

Useful diagnostic output.

```
/user/home/tw23150/Mods/T3E/is92a_co2_vn4.5.mod
```

Required to allow the ocean model to read the CO₂ pathway.

### CO₂ pathway

Starting value:

```
4.25418e-04
```

Configuration:

- linear year count = 1
- start year = 1850
- exponential increase begins in 1851
- growth rate = 1% yr⁻¹

### Ocean CO₂ file

Copy:

```
/user/home/tw23150/co2_conc.dat
```

to:

```
datam/dump2hold
```

This file provides the CO₂ pathway to the ocean model.

Possible approaches:

- edit the file to match the simulation start date
- reset the model start date to 1850

---

## xpzad: 1% BGC

Use:

```
/user/home/tw23150/mods/carb_no_rad_presc.mf77
```

All other settings identical to xpzac.

---

## xpzae: 1% RAD

Use:

```
/user/home/tw23150/mods/carb_no_veg_presc.mf77
```

---

## xpzaf: 4×CO₂

Copy from:

- xpzab

Do **not** copy from the 1% runs.

### Configuration

Reset simulation year:

```
1850
```

Set atmospheric CO₂:

```
1.70170e-03
```

Set ocean carbon-cycle CO₂:

```
1120 ppm
```

Remember atmosphere and ocean settings must both be updated manually.

---

## xpzag: Emissions-driven Control

Suggested duration:

- 200-year test
- continue toward approximately 1200 years total

Reset start date:

```
1650
```

allowing the spun-up state to reach 1850.

### Interactive CO₂ setup

Enable tracers.

Select:

```
CO₂ from interactive carbon cycle
```

Initial value:

```
4.25418e-04
```

Do not enable emissions.

### RECONA

```fortran
### Tracer fields ###
&ITEMS ITEM=61,DOMAIN=1,SOURCE=6,USER_PROG_RCONST=1.0000e-06 &END

### CO2 Field for interactive carbon cycle ###
&ITEMS ITEM=250,DOMAIN=1,SOURCE=6,USER_PROG_RCONST=0.0e-00 &END
&ITEMS ITEM=251,DOMAIN=1,SOURCE=6,USER_PROG_RCONST=0.0e-00 &END
&ITEMS ITEM=252,DOMAIN=1,SOURCE=6,USER_PROG_RCONST=4.25418e-04 &END
```

### RECONO

```fortran
&ITEMS ITEM=200,DOMAIN=1,SOURCE=6,USER_PROG_RCONST=280.0e-00 &END
```

### Atmosphere STASH

Add:

```
Section 0 Item 252
```

Profiles:

- TDAYMN
- DA1
- UPA2O (TAG=10)

### Ocean STASH

Add:

```
Section 30 Item 249
```

Profiles:

- TDAYMN
- DIAG
- UPO2A (TAG=11)

Note: day-1 coupling fields may be missing and can affect diagnostics but should not affect the model integration.

---

## xpzah: Flat-10 Emissions

Branch from:

- xpzag

Use:

```
/user/home/tw23150/dumps/ancil/qrclim.co2.flat10_500
```

Update frequency:

```
monthly
```

### CO₂E panel

Specify:

- emissions file
- monthly updates

Check:

```
L_CO2_EMITS=.TRUE.
```

in:

```
CNTLATM
```

Suggested duration:

- 300–400 years

---

## xpzai: Flat10-ZEC

Branch:

- from Flat-10 after 100 years (1950)

Configuration:

- remove emissions ancillary
- initialise emissions to zero

---

## xpzaj: Flat10-CDR

Branch:

- from Flat-10 after 100 years (1950)

Use:

```
flat10_cdr_400
```

emissions ancillary.

### Suggested duration

- 200 years

ZEC can be extended beyond this if desired.

---

## xpzak: Historical Run

Run with:

- time-varying emissions
- potentially additional greenhouse gases

### Evaluation

Add automated post-processing and evaluation:

- BGCVal (ocean)
- ILAMB (land)
- RECCAP-style diagnostics

---

## Paleo Experiments

### xpzal / xpzam

Develop a standard test suite for:

- one warm climate period
- one cold climate period

Seb to identify suitable palaeo periods.
