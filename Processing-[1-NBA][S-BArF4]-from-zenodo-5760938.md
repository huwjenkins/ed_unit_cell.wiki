## Overview

We process pretty much all microED datasets with the same sequence of DIALS commands:

```
dials.import /path/to/*.mrc goniometer.axes=1,0,0 distance=$distance panel.pedestal=-64
dials.generate_mask imported.expt untrusted.circle='1031 1023 50' untrusted.polygon='0 1010 600 1010 976 1004 988 998 986 1044 978 1041 650 1051 0 1051'
dials.apply_mask imported.expt mask=pixels.mask
dials.find_spots masked.expt [spot finding options] nproc=$nproc
dials.search_beam_position masked.expt strong.refl
dials.index optimised.expt strong.refl [indexing options] detector.fix=distance
dials.refine indexed.expt indexed.refl detector.fix=distance scan_varying=false output.experiments=refined_static.expt output.reflections=refined_static.refl
dials.refine refined_static.expt refined_static.refl detector.fix=distance scan_varying=true
dials.integrate refined.expt refined.refl nproc=$nproc
```

In order to make this more reproducable I wrote a Python script `process_datasets.py` that reads a JSON file with options and image paths and then runs the commands and reorganises the output by grid and crystal (this is useful when you make a typo in the dataset name for 1 crystal in the middle of a series). 

The script isn't very user friendly. The idea was to separate dataset specific parameters from the actual commands. 



## Initial processing in P1. 

I used DIALS 3.dev.673-g6cb05c3 on Linux. 

Run `process_datasets.py datasets.json` with the following `datasets.json`:

```
{"parameters":{
                "sample":"LD33E_h",
                "njobs":2,
                "nproc":4,
                "spacegroup":null,
                "import":"goniometer.axes=1,0,0 distance=958.5 panel.pedestal=-64",
                "generate_mask":"untrusted.circle='1031 1023 50' untrusted.polygon='0 1010 600 1010 976 1004 988 998 986 1044 978 1041 650  1051 0 1051'",
                "search_beam":true,
                "find_spots":"d_min=0.9",
                "index":"detector.fix=distance",
                "refine":"detector.fix=distance",
                "integrate":""
               },
  "datasets":[
            {"template":"LD33E_h_grid3_xtal4/LD33E_h_grid3_xtal4_####.mrc", "grid":3, "xtal":4},
            {"template":"LD33E_h_grid3_xtal12/LD33E_h_grid3_xtal12_####.mrc", "grid":3, "xtal":12},
            {"template":"LD33E_h_grid4_xtal1/LD33E_h_grid4_xtal1_####.mrc", "grid":4, "xtal":1},
            {"template":"LD33E_h_grid4_xtal3/LD33E_h_grid4_xtal3_####.mrc", "grid":4, "xtal":3},
            {"template":"LD33E_h_grid4_xtal4/LD33E_h_grid4_xtal4_####.mrc", "grid":4, "xtal":4},
            {"template":"LD33E_h_grid4_xtal10/LD33E_h_grid4_xtal10_####.mrc", "grid":4, "xtal":10},
            {"template":"LD33E_h_grid4_xtal12/LD33E_h_grid4_xtal12_####.mrc", "grid":4,"xtal":12},
            {"template":"LD33E_h_grid4_xtal14/LD33E_h_grid4_xtal14_####.mrc", "grid":4,"xtal":14},
            {"template":"LD33E_h_grid4_xtal17/LD33E_h_grid4_xtal17_####.mrc", "grid":4,"xtal":17}
            ]
}
```

"LD33E_h" was an internal sample name. This will run process 2 datasets in parallel using 4 cores for each dataset in the steps in DIALS that can use multiple CPUs. You should adjust `njobs` and `ncores` for your workstation. 

You should see a couple of datasets index to a different triclinic cell:

```
grid3/xtal012: 13.650(12) 13.72(3) 20.212(3) 88.88(6) 89.03(4) 88.45(16)
grid3/xtal004: 13.65(4) 13.71(5) 20.294(7) 88.86(12) 88.53(9) 88.9(4)
grid4/xtal001: 13.424(19) 13.648(8) 20.3206(9) 88.603(15) 89.13(2) 88.05(10)
grid4/xtal003: 19.0497(12) 19.627(3) 20.2970(12) 91.767(10) 90.185(6) 89.623(8)
grid4/xtal004: 19.018(3) 19.35(3) 20.3192(13) 91.62(4) 90.028(11) 89.89(5)
grid4/xtal010: 13.62(3) 13.653(9) 20.246(19) 88.45(9) 88.92(14) 88.61(13)
grid4/xtal012: 13.5951(16) 13.5529(12) 20.310(2) 88.593(9) 88.575(15) 88.083(10)
grid4/xtal014: 13.52(3) 13.614(11) 20.253(3) 88.44(3) 89.22(5) 87.76(16)
grid4/xtal017: 13.6246(9) 13.89(4) 20.300(3) 88.50(7) 88.893(8) 88.57(4)
```

The triclinic cell with a ~ b ~ 13.5 and c ~ 20.3 can be transformed to the centred monoclinic cell which matches the starting NBD complex. If you look at the % of indexed reflections for each dataset they look reasonable:

```
Dataset       # indexed   # unindexed   % indexed
grid3/xtal004       153            39       79.7%
grid3/xtal012       351            24       93.6%
grid4/xtal001       680            88       88.5%
grid4/xtal003       851            22       97.5%
grid4/xtal004       724            27       96.4%
grid4/xtal010       453            37       92.4%
grid4/xtal012       585            52       91.8%
grid4/xtal014       467            69       87.1%
grid4/xtal017       611            96       86.4%
```

but grid4/xtal003 and grid4/xtal003 indexed to a ~ 19, b ~ 19.5 c ~ 20.3 alpha ~ 91.6 beta ~ gamma ~ 90 which can be transformed to a primitive monoclinic cell have a higher % of spots indexed. 

From processing many datasets of this sample we knew it was possible in some cases to change the solution found by `dials.index` by varying the image range. eg for grid4/xtal001

`dials.index optimised.expt strong.refl detector.fix=distance image_range=0,14` gives:

```
RMSDs by experiment:
+-------+--------+----------+----------+------------+
|   Exp |   Nref |   RMSD_X |   RMSD_Y |     RMSD_Z |
|    id |        |     (px) |     (px) |   (images) |
|-------+--------+----------+----------+------------|
|     0 |    541 |   0.3785 |  0.43921 |    0.26581 |
+-------+--------+----------+----------+------------+

Unit cell: 18.7906(8), 19.4567(7), 20.3216(6), 91.591(3), 89.713(5), 91.009(5)

+------------+-------------+---------------+-------------+
|   Imageset |   # indexed |   # unindexed | % indexed   |
|------------+-------------+---------------+-------------|
|          0 |         581 |            20 | 96.7%       |
+------------+-------------+---------------+-------------+
```

but `dials.index optimised.expt strong.refl detector.fix=distance image_range=0,15` gives:

```
RMSDs by experiment:
+-------+--------+----------+----------+------------+
|   Exp |   Nref |   RMSD_X |   RMSD_Y |     RMSD_Z |
|    id |        |     (px) |     (px) |   (images) |
|-------+--------+----------+----------+------------|
|     0 |    517 |   0.3874 |  0.44598 |    0.26799 |
+-------+--------+----------+----------+------------+

Unit cell: 13.6462(3), 13.4077(3), 20.3218(6), 89.056(4), 88.662(3), 88.026(2)

+------------+-------------+---------------+-------------+
|   Imageset |   # indexed |   # unindexed | % indexed   |
|------------+-------------+---------------+-------------|
|          0 |         554 |            81 | 87.2%       |
+------------+-------------+---------------+-------------+
```

We therefore supplied cell parameters and P2 spacegroup to `dials.index` by changing the top of `datasets.json` to:

```
{"parameters":{
               "sample":"LD33E_h",
               "spacegroup":"P2",
               "import":"goniometer.axes=1,0,0 distance=958.5 panel.pedestal=-64",
               "generate_mask":"untrusted.circle='1031 1023 50' untrusted.polygon='0 1010 600 1010 976 1004 988 998 986 1044 978 1041 650 1051 0 1051'",
               "search_beam":true,
               "find_spots":"d_min=0.9",
               "index":"detector.fix=distance unit_cell=19.5,19,20.5,90,91.5,90",
               "refine":"detector.fix=distance",
               "integrate":""
 },
```