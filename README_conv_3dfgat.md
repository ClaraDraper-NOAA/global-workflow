# Conventional obs 3DVar-FGAT experiments: GSI and JEDI

This branch runs two deterministic cycling experiments on Ursa, one using GSI and one using JEDI.
Both use 3DVar-FGAT (no ensemble) and assimilate the same conventional observations.
The forecasts and analyses are at C384.

## 1. Clone

```bash
git clone --recurse-submodules -b <branch> <repository URL> global-workflow
cd global-workflow
```

`<branch>` and `<repository URL>` are for the global-workflow fork that holds this branch.
GSI is cloned from a fork (see `.gitmodules`). Some JEDI submodules are in JCSDA-internal, so you
need GitHub access to that organization.

## 2. Build and link

```bash
cd sorc
./build_all.sh -c -A <hpc_account> gfs gsi gdas
./link_workflow.sh
cd ..
```

## 3. Set up the experiments

```bash
cd dev/workflow
source ../ush/gw_setup.sh
export HPC_ACCOUNT=<hpc_account>
export RUNTESTS=/path/for/output
pslot=conv_gsi_C384  ./create_experiment.py --yaml ../ci/cases/weekly/C384_conv_3dfgat_gsi.yaml
pslot=conv_jedi_C384 ./create_experiment.py --yaml ../ci/cases/weekly/C384_conv_3dfgat_jedi.yaml
```

This creates `${RUNTESTS}/EXPDIR/<pslot>` and `${RUNTESTS}/COMROOT/<pslot>` for each experiment.
The dates are set by `idate` and `edate` in the two case files.

## 4. Run

Each experiment directory has a `<pslot>.crontab` file that can be added to your crontab. To run by
hand instead, repeat this for each experiment until it finishes:

```bash
module load rocoto
cd ${RUNTESTS}/EXPDIR/<pslot>
rocotorun -w <pslot>.xml -d <pslot>.db
```

Use `rocotostat` with the same arguments to check progress.

## Observations

Both experiments assimilate the observations below. The numbers are the prepbufr report types, and
the satellites are those available in April 2023. For GSI they are set in
`parm/conv_3dfgat/convinfo`, and for JEDI in GDASApp `parm/atm/atm_obs_list.yaml.j2` and the
observation templates.

| Observations | Variables (report types) |
|---|---|
| Radiosondes and pibals | ps, T, q (120); wind (220, 221) |
| Land surface stations | ps, T2m, q2m (181, 187) |
| Ships and buoys | ps, T, q (180); wind (280, 282) |
| Aircraft | T (130, 131, 133, 134, 135); q (133); wind (230, 231, 233, 234, 235) |
| ASCAT winds | Metop-B, Metop-C (290) |
| Satellite winds (AMVs) | GOES-16, GOES-18 (245-247); Himawari-9 (242, 250, 252); Meteosat-9, Meteosat-10 (243, 253, 254); AVHRR on Metop-B, Metop-C, NOAA-15, NOAA-18, NOAA-19 (244); MODIS on Terra, Aqua (257-259); VIIRS on NOAA-20, S-NPP (260); LeoGeo (255) |

Dropsondes, wind profilers, radiances, GNSS-RO and ozone are not assimilated.

The observations are restricted (rstprod), so you need rstprod access.
The IODA files for JEDI are in `/scratch4/BMC/gsienkf/Clara.Draper/OBSFORGE` (`IODADIR` in
`dev/ci/cases/yamls/conv_3dfgat_jedi.yaml`), for 00Z 2 April to 18Z 5 April 2023. JEDI stops if any
expected file is missing.

There are no ASCAT observations for 00Z 5 April (for GSI or JEDI), so the IODA files for that cycle
contain no observations.

## Main differences between this GSI run and the workflow default

Compared with the workflow's default GSI run without an ensemble. Most are set at the end of
`dev/parm/config/gfs/config.anal`.

- **Observations:** only those listed above. T2m and q2m are assimilated, ignoring their prepbufr
  quality marks (`ignore_2mQM`). Where a station reports several times, the report closest to the
  analysis time is used (`l_closeobs`).
- **Aircraft:** no temperature bias correction.
- **Quality control:** no variational QC (`nvqc`).
- **Minimization:** 1 outer loop of 50 iterations (default: 2 of 100).
- **Background errors:** same file as JEDI, and not flow-dependent (`bkgv_flowdep`).
- **Constraints:** TLNMC option 1 (default: 2). No dry mass or negative/supersaturated humidity
  constraints (`ljcpdry`, `factqmin`, `factqmax`).
- **Increments:** no IAU, and humidity and cloud increments are kept in the stratosphere (default:
  set to zero).
- **SST:** no NSST analysis, and NSST is not coupled to the forecast.
- **Code:** GSI is from a fork, with changes that let JEDI reproduce it: duplicate T, q and ps reports
  are matched by station ID rather than location, and T and q use the land cover class.

## Resolution and background errors

The resolution is `resdetatmos` in the two case files (`C384_conv_3dfgat_gsi.yaml` and
`C384_conv_3dfgat_jedi.yaml`), and must be the same in both. The analysis is at the forecast
resolution, which is the workflow default without an ensemble.

The gsibec background error files are in `/scratch4/BMC/gsienkf/Clara.Draper/fix_gsibec/20260713`,
which is set under `fix_files` in `dev/ci/cases/yamls/conv_3dfgat_gsi.yaml` and
`conv_3dfgat_jedi.yaml`. The README there describes the settings.
