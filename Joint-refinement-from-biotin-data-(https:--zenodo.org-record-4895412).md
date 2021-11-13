# Refinement of detector distance and unit cell parameters from multiple crystals

Here are the instructions to reproduce the results. I used DIALS 3.7.0-g897f05b2d-release. 

The raw data (11 datasets from 11 crystals) are available on [zenodo](https://zenodo.org/record/4895412). The detector distance reported on zenodo (838.5 mm) was calibrated earlier on in the microscope session by recording data from an aluminium [calibration specimen](https://www.agarscientific.com/camera-length) and fitting rings to the unit cell of aluminium - 4.0494 Å. 

## Triclinic

First process all datasets separately using a standard DIALS workflow:

`dials.import /path/to/"${dataset}/"${dataset}"_*.mrc goniometer.axes=1,0,0 distance=838.5 panel.pedestal=-64`

I applied a pedestal of -64 to deal with the negative background at high resolution which stops DIALS modelling the background leading to failure to profile fit these reflections (https://github.com/dials/dials/issues/1732). The direct beam (blocked by the beam stop!) was aligned with the centre of the detector using diffraction shift whist observing the first powder ring from the calibration standard (live view on Ceta-D and circle on the screen in TIA). This means the default beam centre (centre of the detector) is an accurate enough starting point for `dials.search_beam_centre` to refine it:

```
xtal_001: Shift: -0.33, -0.15 mm (-11.8, -5.5 px)
xtal_002: Shift: -0.25, -0.12 mm (-9.1, -4.3 px)
xtal_003: Shift: -0.25, -0.10 mm (-8.9, -3.4 px)
xtal_004: Shift: -0.22, -0.09 mm (-7.9, -3.1 px)
xtal_005: Shift: -0.25, -0.10 mm (-9.1, -3.7 px)
xtal_006: Shift: -0.16, -0.11 mm (-5.9, -3.8 px)
xtal_007: Shift: -0.15, -0.07 mm (-5.2, -2.6 px)
xtal_008: Shift: -0.13, -0.10 mm (-4.7, -3.5 px)
xtal_009: Shift: -0.25, -0.09 mm (-9.1, -3.1 px)
xtal_010: Shift: -0.28, -0.07 mm (-9.9, -2.6 px)
xtal_011: Shift: -0.25, -0.10 mm (-9.0, -3.5 px)
```

Rest of processing is very standard:

```
dials.generate_mask imported.expt untrusted.circle='1031 1023 50' untrusted.polygon='0 1010 600 1010 976 1004 988 998 986 1044 978 1041 650 1051 0 1051'
dials.apply_mask imported.expt mask=pixels.mask
dials.find_spots masked.expt d_min=0.8 nproc="${nproc}"
dials.search_beam_position masked.expt strong.refl
dials.index optimised.expt strong.refl detector.fix=distance
dials.refine indexed.expt indexed.refl detector.fix=distance scan_varying=false output.experiments=refined_static.expt output.reflections=refined_static.refl
dials.refine refined_static.expt refined_static.refl detector.fix=distance scan_varying=true
dials.integrate refined.expt refined.refl nproc="${nproc}"
```

Now we have 11 integrated datasets:

`find . -name integrated.expt -exec dials.show {} + |grep Unit`

```
    Unit cell: 5.2141(6), 10.330(3), 20.987(5), 90.11(3), 90.443(13), 89.802(13)
    Unit cell: 5.19761(5), 10.3892(4), 20.9937(16), 90.018(7), 90.100(4), 90.207(2)
    Unit cell: 5.2275(4), 10.3590(18), 20.987(3), 89.878(15), 90.147(7), 90.320(7)
    Unit cell: 5.2192(4), 10.350(4), 21.020(2), 90.14(2), 89.748(8), 90.127(14)
    Unit cell: 5.2234(5), 10.3702(8), 20.934(8), 89.836(14), 89.673(14), 89.716(7)
    Unit cell: 5.2306(2), 10.3440(11), 21.005(2), 89.805(10), 89.752(5), 89.716(6)
    Unit cell: 5.2321(3), 10.3408(6), 21.012(5), 90.048(11), 90.279(9), 90.142(5)
    Unit cell: 5.2257(6), 10.3270(10), 21.047(13), 90.01(2), 90.35(2), 89.986(9)
    Unit cell: 5.2150(3), 10.3483(16), 21.021(3), 89.918(13), 89.625(6), 89.856(7)
    Unit cell: 5.2231(5), 10.360(3), 20.963(2), 89.855(18), 89.962(9), 89.697(11)
    Unit cell: 5.2212(4), 10.3795(9), 21.085(8), 90.326(11), 89.991(16), 90.110(6)
```

Which can be scaled together:


`dials.scale xtal_0{01..11}/integrated.{expt,refl} intensity_choice=profile physical.absorption_correction=false d_min=0.75`

I used profile fitted reflections because the decision making from this table seemed a bit arbitrary:

```
+----------------+---------+---------+
| Combination    |   CC1/2 |   Rmeas |
|----------------+---------+---------|
| prf only       | 0.99477 | 0.19296 |
| sum only       | 0.98701 | 0.23765 |
| Imid = 468.23  | 0.98966 | 0.18284 |
| Imid = 9920.33 | 0.8958  | 0.42609 |
| Imid = 992.03  | 0.98918 | 0.21047 |
| Imid = 99.2    | 0.98651 | 0.20366 |
+----------------+---------+---------+
```

and turned absorption correction off because I'm not confident the model is appropriate for electron diffraction data. That gives some reasonable merging statistics:

```
High resolution limit                           0.75    2.03    0.75
Low resolution limit                           10.50   10.50    0.76
Completeness                                  100.0   100.0   100.0
Multiplicity                                   11.0     8.9    10.7
I/sigma                                         8.2    41.9     1.0
Rmerge(I)                                     0.250   0.091   1.197
Rmerge(I+/-)                                  0.242   0.087   1.165
Rmeas(I)                                      0.263   0.097   1.258
Rmeas(I+/-)                                   0.270   0.099   1.295
Rpim(I)                                       0.079   0.032   0.380
Rpim(I+/-)                                    0.115   0.046   0.552
CC half                                       0.993   0.997   0.625
Anomalous completeness                         99.9    98.6   100.0
Anomalous multiplicity                          5.5     4.5     5.4
Anomalous correlation                        -0.058  -0.122  -0.032
Anomalous slope                               0.561
dF/F                                          0.116
dI/s(dI)                                      0.572
Total observations                            61427    2603    2804
Total unique                                   5602     292     262
```

`dials.compute_delta_cchalf scaled.{expt,refl} dmin=1.0`

```
Dataset: 7, ΔCC½: -1.988
Dataset: 6, ΔCC½: -1.185
Dataset: 4, ΔCC½: 1.592
Dataset: 1, ΔCC½: 1.680
Dataset: 8, ΔCC½: 1.765
Dataset: 5, ΔCC½: 2.147
Dataset: 2, ΔCC½: 2.271
Dataset: 9, ΔCC½: 2.307
Dataset: 3, ΔCC½: 2.417
Dataset: 10, ΔCC½: 2.470
Dataset: 0, ΔCC½: 2.630
```

suggests datasets 6 and 7 (xtal7 and xtal8) are a bit worse than the others but for the purpose of refining the distance more datasets are probably better?

Now we can filter out the scaled reflections:

`dials.filter_reflections scaled.refl flag_expression="scaled&integrated_prf"`

and refine static unit cells for all datasets together:

`dials.refine scaled.expt filtered.refl output.experiments=joint_refined.expt output.reflections=joint_refined.refl detector.fix_list=Tau2,Tau3 scan_varying=false`

This takes a while and the unit cells for each dataset are pretty close to that [expected](https://www.ccdc.cam.ac.uk/structures/Search?Ccdcid=biotin01) for biotin: 

`dials.show joint_refined.expt |grep Unit`

```
    Unit cell: 5.214(2), 10.328(4), 20.978(9), 90.051(7), 90.368(3), 89.789(4)
    Unit cell: 5.198(2), 10.389(5), 20.993(9), 90.016(13), 90.100(4), 90.205(8)
    Unit cell: 5.227(2), 10.372(4), 20.992(9), 89.864(4), 90.124(2), 90.343(2)
    Unit cell: 5.219(2), 10.349(4), 21.021(9), 90.180(6), 89.710(3), 90.149(4)
    Unit cell: 5.223(2), 10.374(4), 20.953(9), 89.809(5), 89.606(4), 89.741(3)
    Unit cell: 5.231(2), 10.341(4), 20.998(9), 89.836(6), 89.776(3), 89.715(4)
    Unit cell: 5.232(2), 10.351(4), 21.027(9), 89.812(4), 90.290(4), 90.121(3)
    Unit cell: 5.226(2), 10.327(4), 21.047(9), 90.029(6), 90.381(5), 89.982(3)
    Unit cell: 5.215(2), 10.348(4), 21.027(9), 89.962(6), 89.616(3), 89.848(4)
    Unit cell: 5.224(2), 10.345(4), 20.953(9), 89.987(5), 89.944(3), 89.694(3)
    Unit cell: 5.222(2), 10.371(4), 21.066(9), 90.383(5), 89.946(5), 90.083(3)
```

and the refined detector distances (`dials.show joint_refined.expt | grep distance`):

```
  distance: 837.681
  distance: 838.504
  distance: 838.631
  distance: 838.382
  distance: 838.408
  distance: 838.497
  distance: 838.745
  distance: 838.39
  distance: 838.42
  distance: 838.198
  distance: 837.935
```

have a mean and standard deviation of 838.34 mm and 0.29 mm respectively.

## Orthorhombic 

Repeating the process but imposing the known orthorhombic symmetry. Only difference was in the indexing step:

`dials.index optimised.expt strong.refl detector.fix=distance space_group=P222`

After integration:

```
    Unit cell: 5.2093(6), 10.3258(19), 20.967(4), 90.0, 90.0, 90.0
    Unit cell: 5.1962(5), 10.359(4), 21.005(2), 90.0, 90.0, 90.0
    Unit cell: 5.2296(4), 10.3635(15), 20.960(3), 90.0, 90.0, 90.0
    Unit cell: 5.2188(5), 10.331(2), 21.020(2), 90.0, 90.0, 90.0
    Unit cell: 5.2193(6), 10.3688(11), 21.017(9), 90.0, 90.0, 90.0
    Unit cell: 5.2276(2), 10.3152(8), 20.9873(17), 90.0, 90.0, 90.0
    Unit cell: 5.2301(4), 10.3363(7), 20.978(5), 90.0, 90.0, 90.0
    Unit cell: 5.2243(6), 10.3275(10), 20.919(10), 90.0, 90.0, 90.0
    Unit cell: 5.2161(4), 10.3396(14), 21.027(2), 90.0, 90.0, 90.0
    Unit cell: 5.2212(5), 10.339(3), 20.9536(19), 90.0, 90.0, 90.0
    Unit cell: 5.2205(5), 10.3748(11), 21.130(9), 90.0, 90.0, 90.0
```

Scaled as before:

```
                                             Overall    Low     High
High resolution limit                           0.75    2.03    0.75
Low resolution limit                           10.49   10.49    0.76
Completeness                                  100.0   100.0   100.0
Multiplicity                                   37.0    24.7    38.2
I/sigma                                        11.2    46.4     1.5
Rmerge(I)                                     0.259   0.120   0.965
Rmerge(I+/-)                                  0.257   0.119   0.962
Rmeas(I)                                      0.262   0.122   0.978
Rmeas(I+/-)                                   0.264   0.122   0.985
Rpim(I)                                       0.043   0.023   0.155
Rpim(I+/-)                                    0.056   0.029   0.212
CC half                                       0.997   0.997   0.871
Anomalous completeness                        100.0   100.0   100.0
Anomalous multiplicity                         21.9    18.1    21.1
Anomalous correlation                        -0.050   0.203  -0.101
Anomalous slope                               0.518
dF/F                                          0.072
dI/s(dI)                                      0.536
Total observations                            61870    2790    2824
Total unique                                   1673     113      74
```

Refined unit cells are very variable:

```
    Unit cell: 5.095(19), 10.07(4), 20.50(8), 90.0, 90.0, 90.0
    Unit cell: 5.20(2), 10.37(4), 21.00(8), 90.0, 90.0, 90.0
    Unit cell: 5.36(2), 10.62(4), 21.49(9), 90.0, 90.0, 90.0
    Unit cell: 5.17(2), 10.24(4), 20.83(8), 90.0, 90.0, 90.0
    Unit cell: 4.881(17), 9.70(3), 19.69(7), 90.0, 90.0, 90.0
    Unit cell: 5.36(2), 10.56(4), 21.48(9), 90.0, 90.0, 90.0
    Unit cell: 5.22(2), 10.32(4), 20.95(8), 90.0, 90.0, 90.0
    Unit cell: 5.43(2), 10.72(4), 21.73(9), 90.0, 90.0, 90.0
    Unit cell: 5.072(19), 10.05(4), 20.48(8), 90.0, 90.0, 90.0
    Unit cell: 5.25(2), 10.43(4), 21.05(8), 90.0, 90.0, 90.0
    Unit cell: 5.18(2), 10.29(4), 21.01(8), 90.0, 90.0, 90.0
```

As detector distance has refined to unrealistic values for some experiments:

```
  distance: 818.262
  distance: 838.215
  distance: 859.21
  distance: 831.043
  distance: 783.654
  distance: 858.472
  distance: 836.911
  distance: 870.503
  distance: 815.165
  distance: 842.757
  distance: 831.781
```

Constraining detector distance to be the same for all experiments helps here:

` dials.refine scaled.expt filtered.refl output.experiments=joint_refined.expt output.reflections=joint_refined.refl detector.fix_list=Tau2,Tau3 scan_varying=false detector.constraints.parameter=Dist`

```
    Unit cell: 5.218, 10.309, 20.997, 90.000, 90.000, 90.000
    Unit cell: 5.195, 10.364, 20.992, 90.000, 90.000, 90.000
    Unit cell: 5.228, 10.360, 20.956, 90.000, 90.000, 90.000
    Unit cell: 5.217, 10.325, 21.008, 90.000, 90.000, 90.000
    Unit cell: 5.219, 10.369, 21.056, 90.000, 90.000, 90.000
    Unit cell: 5.230, 10.311, 20.971, 90.000, 90.000, 90.000
    Unit cell: 5.228, 10.333, 20.976, 90.000, 90.000, 90.000
    Unit cell: 5.222, 10.321, 20.916, 90.000, 90.000, 90.000
    Unit cell: 5.213, 10.328, 21.046, 90.000, 90.000, 90.000
    Unit cell: 5.220, 10.372, 20.926, 90.000, 90.000, 90.000
    Unit cell: 5.221, 10.368, 21.168, 90.000, 90.000, 90.000
```

Distance refines to 837.93 mm. 

Interestingly (?) for the non-constrained case the refinement steps look like this:

```
+--------+--------+----------+----------+------------+
|   Step |   Nref |   RMSD_X |   RMSD_Y |   RMSD_Phi |
|        |        |     (mm) |     (mm) |      (deg) |
|--------+--------+----------+----------+------------|
|      0 |  44893 | 0.28799  | 0.16959  |    0.65116 |
|      1 |  44893 | 0.19161  | 0.11912  |    0.664   |
|      2 |  44893 | 0.086277 | 0.061075 |    0.67712 |
|      3 |  44893 | 0.040313 | 0.037509 |    0.67402 |
|      4 |  44893 | 0.036246 | 0.035948 |    0.65455 |
|      5 |  44893 | 0.035291 | 0.035641 |    0.62326 |
|      6 |  44893 | 0.033962 | 0.035262 |    0.5679  |
|      7 |  44893 | 0.03276  | 0.035956 |    0.48511 |
|      8 |  44893 | 0.032474 | 0.03492  |    0.44055 |
|      9 |  44893 | 0.032381 | 0.034942 |    0.39944 |
|     10 |  44893 | 0.032408 | 0.034841 |    0.38301 |
|     11 |  44893 | 0.03243  | 0.034832 |    0.37838 |
|     12 |  44893 | 0.032438 | 0.034828 |    0.37759 |
|     13 |  44893 | 0.03244  | 0.034828 |    0.37747 |
|     14 |  44893 | 0.03244  | 0.034828 |    0.37743 |
|     15 |  44893 | 0.032442 | 0.034825 |    0.37736 |
|     16 |  44893 | 0.032459 | 0.034804 |    0.37719 |
|     17 |  44893 | 0.032463 | 0.034798 |    0.37702 |
|     18 |  44893 | 0.032464 | 0.034796 |    0.37685 |
|     19 |  44893 | 0.032464 | 0.034795 |    0.37669 |
|     20 |  44893 | 0.032464 | 0.034794 |    0.37654 |
|     21 |  44893 | 0.032462 | 0.034795 |    0.37641 |
|     22 |  44893 | 0.032461 | 0.034795 |    0.3763  |
|     23 |  44893 | 0.03246  | 0.034796 |    0.3762  |
|     24 |  44893 | 0.032458 | 0.034796 |    0.37612 |
|     25 |  44893 | 0.032456 | 0.034797 |    0.37605 |
|     26 |  44893 | 0.032454 | 0.034798 |    0.37599 |
|     27 |  44893 | 0.032453 | 0.034799 |    0.37594 |
|     28 |  44893 | 0.032451 | 0.034799 |    0.37591 |
+--------+--------+----------+----------+------------+
```

After 10 iterations (`dials.refine scaled.expt filtered.refl output.experiments=joint_refined.expt output.reflections=joint_refined.refl detector.fix_list=Tau2,Tau3 scan_varying=false max_iterations=10`)

Distances are ok:

```
  distance: 836.789
  distance: 838.03
  distance: 838.273
  distance: 838.164
  distance: 837.99
  distance: 837.646
  distance: 838.246
  distance: 838.273
  distance: 838.402
  distance: 837.946
  distance: 837.89
```

But at 20 iterations it's getting worse:
```
  distance: 829.516
  distance: 838.102
  distance: 847.701
  distance: 835.538
  distance: 815.109
  distance: 846.345
  distance: 837.615
  distance: 851.95
  distance: 829.487
  distance: 839.805
  distance: 835.472
```

This could be controlled with use of `absolute_cutoffs` and `rmsd_cutoff=absolute` options to `dials.refine` NB `RMSD_Phi` is _reported_ in degrees but the target value in `absolute_cutoffs` needs to be in radians! 

## Using only strong reflections.

By default `dials.two_theta_refine` uses only strong reflections for refinement and does no outlier rejection. Let's try that.

### P1

`dials.filter_reflections scaled.{expt,refl} flag_expression="scaled&integrated_prf&strong"`

`dials.refine scaled.expt filtered.refl output.experiments=joint_refined.expt output.reflections=joint_refined.refl detector.fix_list=Tau2,Tau3 scan_varying=false outlier.algorithm=null`

Refined distances:

```
  distance: 838.632
  distance: 838.385
  distance: 838.616
  distance: 838.434
  distance: 838.229
  distance: 838.544
  distance: 838.44
  distance: 838.519
  distance: 838.634
  distance: 838.323
  distance: 838.635
```

Mean 838.49 mm standard deviation 0.13 mm.

### P222

As above. Now refinement converges in 14 iterations:

```
+--------+--------+----------+----------+------------+
|   Step |   Nref |   RMSD_X |   RMSD_Y |   RMSD_Phi |
|        |        |     (mm) |     (mm) |      (deg) |
|--------+--------+----------+----------+------------|
|      0 |  10547 | 0.21753  | 0.16341  |    1.2412  |
|      1 |  10547 | 0.16447  | 0.12598  |    1.2484  |
|      2 |  10547 | 0.092588 | 0.073767 |    1.2496  |
|      3 |  10547 | 0.040638 | 0.033967 |    1.2123  |
|      4 |  10547 | 0.027259 | 0.023877 |    1.1122  |
|      5 |  10547 | 0.026305 | 0.024002 |    0.94471 |
|      6 |  10547 | 0.025702 | 0.02453  |    0.70604 |
|      7 |  10547 | 0.025186 | 0.024579 |    0.48871 |
|      8 |  10547 | 0.025015 | 0.02312  |    0.384   |
|      9 |  10547 | 0.024914 | 0.022858 |    0.33314 |
|     10 |  10547 | 0.024903 | 0.022682 |    0.32524 |
|     11 |  10547 | 0.024903 | 0.022666 |    0.32395 |
|     12 |  10547 | 0.024905 | 0.022666 |    0.32359 |
|     13 |  10547 | 0.024906 | 0.022666 |    0.32353 |
|     14 |  10547 | 0.024906 | 0.022666 |    0.32352 |
+--------+--------+----------+----------+------------+
```

Unit cells look good:

```
    Unit cell: 5.208(10), 10.33(2), 20.97(4), 90.0, 90.0, 90.0
    Unit cell: 5.197(10), 10.36(2), 21.01(4), 90.0, 90.0, 90.0
    Unit cell: 5.230(10), 10.37(2), 20.97(4), 90.0, 90.0, 90.0
    Unit cell: 5.218(10), 10.33(2), 21.02(4), 90.0, 90.0, 90.0
    Unit cell: 5.218(10), 10.36(2), 21.00(4), 90.0, 90.0, 90.0
    Unit cell: 5.227(10), 10.32(2), 20.99(4), 90.0, 90.0, 90.0
    Unit cell: 5.230(10), 10.34(2), 20.97(4), 90.0, 90.0, 90.0
    Unit cell: 5.224(10), 10.33(2), 20.91(4), 90.0, 90.0, 90.0
    Unit cell: 5.215(10), 10.34(2), 21.02(4), 90.0, 90.0, 90.0
    Unit cell: 5.220(10), 10.34(2), 20.95(4), 90.0, 90.0, 90.0
    Unit cell: 5.221(10), 10.38(2), 21.14(4), 90.0, 90.0, 90.0
```

And refined detector distances are similar to triclinic case:
```
  distance: 838.513
  distance: 838.54
  distance: 838.569
  distance: 838.501
  distance: 838.187
  distance: 838.424
  distance: 838.431
  distance: 838.431
  distance: 838.37
  distance: 838.439
  distance: 838.647
```
Mean 838.46 mm standard deviation 0.11 mm. 

This looks like a good approach! 



