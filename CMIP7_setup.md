[Back to HadCM3 for CMIP7](HadCM3_CMIP7.md)

# HadCM3B-ESM CMIP7 Run Setup Instructions

## Overview

Taking the initial run of Paul's test spin-up, **xqifu**, as the baseline. Runs were developed on BC5. Other platforms may require path and configuration changes.

*TO BE UPDATED GIVEN PAUL'S FINAL SET-UP*

The jobs below build incrementally (so each one is built by editing the one before, unless stated otherwise). The first two jobs are designed to perform a new spin-up if different initial conditions are used.

### Concentration-driven experiments

#### xqoja / xqojb

Spin-up and control runs in CO₂ concentration-driven mode.

- **xqoja**: new spin-up to rapidly equilibrate vegetation.
- **xqojb**: control configuration, essentially returning to the xqifw setup.

#### xqojc–xqojf

Sensitivity experiments in CO₂ concentration-driven mode.

##### xqojc: 1% COU

Fully coupled experiment.

Atmosphere, ocean and carbon cycle all experience increasing CO₂.

##### xqojd: 1% BGC

Biogeochemically coupled experiment.

- Carbon cycle experiences increasing CO₂.
- Radiation scheme sees fixed 280 ppm CO₂.

##### xqoje: 1% RAD

Radiatively coupled experiment.

- Radiation scheme experiences increasing CO₂.
- Carbon cycle sees fixed CO₂.

These follow the standard C4MIP feedback experiment design:

- Jones et al. (2016): https://gmd.copernicus.org/articles/9/2853/2016/
- Arora et al. (2013): https://journals.ametsoc.org/view/journals/clim/26/15/jcli-d-12-00494.1.xml
- Arora et al. (2020): https://bg.copernicus.org/articles/17/4173/2020/

The figures from Arora (2020) provide useful benchmarks for comparison.

##### xqojf: 4×CO₂

Used to estimate climate sensitivity.

Although less commonly used for carbon-cycle analysis, this experiment is useful for assessing vegetation responses to strong climate change, including potential Amazon dieback.

### Emissions-driven experiments

#### xqojg–xqojj

These experiments use interactive atmospheric CO₂.

Key requirements:

- Enable CO₂ as an atmospheric tracer.
- Pass atmospheric CO₂ concentration to the ocean model.
- Pass ocean CO₂ fluxes back to the atmosphere.

##### xqojg: Control

No prescribed emissions.

CO₂ should remain approximately constant apart from seasonal and longer-term variability.

##### xqojh: Flat-10

Constant emissions of:

- 10 PgC yr⁻¹
- (equivalent to 10 GtC yr⁻¹)

Run for several hundred years.

##### xqoji: ZEC

Zero Emissions Commitment experiment.

Emissions cease after a specified branching date.

##### xqojj: CDR

Carbon Dioxide Removal experiment.

Emissions become negative after branching from the Flat-10 experiment.

##### xqojk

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

#### xqojl / xqojm

Candidate palaeoclimate testbeds.

Time periods to be confirmed.

---

# Job-by-job Instructions

## xqoja: Spin-up, Equilibrium TRIFFID

Duration:

- 40 years
- 8 × 5-year TRIFFID periods

Copy from:

- xqifu

Can start from any dump.

### Required modifications

### TRIFFID equilibrium mode
-> Atmosphere
     -> Scientific Parameters and Sections
       -> Section by section choices
         -> Vegetation Distribution

check:
- Phenology enabled
- 1-day phenology period


change:
- TRIFFID equilibrium mode - turn on
- TRIFFID period - set to 1800-day (5 years)

### vegetation diagnostics:

- set TTRIFFID instantaneous output every 86400 timesteps

### CO₂ settings

Atmospheric CO₂:

```
4.319e-04
```

Equivalent to:

```
284.3 ppm
```

Ocean carbon cycle should also be set to:

```
284.3 ppm
```

Consistency between atmosphere and ocean settings is not checked automatically.

### Notes

- No ocean STASH/diag changes required 

---

## xqojb: Dynamic TRIFFID Spin-up

Duration:

- 200 years

Copy from:

- xqoja

### Changes:

-> Atmosphere
     -> Scientific Parameters and Sections
       -> Section by section choices
         -> Vegetation Distribution

- Switch to dynamic TRIFFID
- TRIFFID period = 10 days

### STASH
- TTRIFFID profile = 480 timesteps

After completion verify:

- vegetation fractions
- carbon stores
- ocean fluxes

have reached steady state.

This run should then continue as the control simulation and branching point for subsequent experiments.

---

## xqojc: 1% COU

This run is the standard CMIP7 1% per year simulation, where atmospheric CO2 increases by 1% per year from the control run start point.

### Additional MODs

### required:
```
/home/b56ad/tw23150.b56ad/mods/is92a_co2_vn4.5.mod
```
Required to allow the ocean model to read the CO₂ pathway.

### optional
```
/home/b56ad/tw23150.b56ad/mods/print_co2.mf77
```

gives useful diagnostic output.

### CO₂ pathway

Needs to be set to correct start value and then increase at 1% per year. In:

 -> Model Selection
   -> Atmosphere
     -> Scientific Parameters and Sections
       -> General physics Constants

```
Entry box: Number of designated years for linear interpolation. 1 minimum.
 Job xqojc: Entry is set to '1'
Entry box: Number of designated years for subsequent exponential increase. See help.
 Job xqojc: Entry is set to '1'
Differences in Table Years and % compound growth of CO2 pa in subsequent years.
>  1851 1.00000
```

ensure the starting value:

```
1850 4.31900e-04
```

### Ocean CO₂ file

The ocean CO2 does not automatically follow the atmosphere. It is a _very_ easy and common bug to forget this. The ocean needs to have a data file in the DATAM directory.

Copy:

```
/home/b56ad/tw23150.b56ad/ancils/CO2/co2_conc_1pc.dat
```
to the run's:

```
~/dump2hold/XXXXX/datam/
```
(and make sure the copy is called co2_conc.dat)


This file provides the CO₂ pathway to the ocean model.

It assumes a start date of 1850

---

## xqojd: 1% BGC

This run is the C4MIP variant of the CMIP7 1% per year simulation, where atmospheric CO2 increases by 1% per year from the control run start point, but only the biogeochemistry sees the change. The radiation scheme sees a fixed pre-industrial value.

### Required MOD

```
/home/b56ad/tw23150.b56ad/mods/carb_no_rad_presc.mf77
```

All other settings identical to xqojc. The **Ocean CO2 file** (co2_conc.dat) is still required. Copy the same one as for the 1% run/xqojc.

---

## xqoje: 1% RAD

**copy from xqojc / 1% run** (this is easier than copying from the 1% BGC run)

This run is the counterpart C4MIP variant of the CMIP7 1% per year simulation, where atmospheric CO2 increases by 1% per year from the control run start point, but only the radiation sees the change. The biogeochemistry scheme sees a fixed pre-industrial value.

### Required MOD

```
/home/b56ad/tw23150.b56ad/mods/carb_no_veg_presc.mf77
```

### Remove MOD

```
/home/b56ad/tw23150.b56ad/mods/is92a_co2_vn4.5.mod
```

The **Ocean CO2 file** (co2_conc.dat) is **NOT**  required for this job, because the ocean does not need to see changing CO2. The ocean CO2 should be set to 284.3 ppm.


---

## xqojf: 4×CO₂

**copy from xqojb / control run**

Do **not** copy from the 1% runs.

### Configuration

Reset simulation year:

```
1850
```

Set atmospheric CO₂:

```
1.7276e-03
```

Set ocean carbon-cycle CO₂:

```
1137.2 ppm
```

All other settings should be the same as the control run

---

## xqojg: Emissions-driven Control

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

## xqojh: Flat-10 Emissions

Branch from:

- xqojg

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

## xqoji: Flat10-ZEC

Branch:

- from Flat-10 after 100 years (1950)

Configuration:

- remove emissions ancillary
- initialise emissions to zero

---

## xqojj: Flat10-CDR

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

## xqojk: Historical Run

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

### xqojl / xqojm

Develop a standard test suite for:

- one warm climate period
- one cold climate period

Seb to identify suitable palaeo periods.
