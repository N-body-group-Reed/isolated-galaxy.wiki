# HPC lessons from the first successful multinode simulation

All of the files referred to below are in the folder **lambb.bench.chk0**
--------------------------------------------------------------------------

This folder might be a saving of data after running for awhile.

What is in all the files with the following kind of name:

arr_some integer.dat

is a data file, i.e. nano on such a file produces non-sense.  (couldn't quickly figure out how to use the **type** command; even putting the full path in front of the filename failed.)

***

What is in all the files with the following kind of name:

Chares_some integer.dat

***

What is in all the files with the following kind of name:

Groups_some integer.dat

***

What is in all the files with the following kind of name:

NodeGroups_some integer.dat

All of the stuff(?) referred to below is in the file **lambb.bench.log**
--------------------------------------------------------------------------

\# Starting ChaNGa version 3.3 commit

\# /home/antpitta/Software/changa/ChaNGa lambb.param

\# Running on 96 processors/ 96 nodes

\# Code compiled: Oct 19 2018 08:21:08

\# Charm defines:

\# Preprocessor macros: CHANGESOFT COOLING_NONE DIFFUSION RTFORCE VSIGVISC HEXADECAPOLE INTERLIS$

\# Key sizes: 8 bytes particle 8 bytes node

\# Load balancers: MultistepLB_notopo

# Parameters:
# dDelta: 3e-05
# iMaxRung: 30
# nSteps: 10
# iStartStep: 0
# iWallRunTime: 0
# killAt: 0
# bEpsAccStep: 1
# bGravStep: 0
# dEta: 0.2
# bCannonical: 1
# bKDK: 1
# bDtAdjust: 0
# bBenchmark: 0
# dGlassDamper: 0
# iOutInterval: 10
# iLogInterval: 1
# iCheckInterval: 10
# iBinaryOutput: 0
# bDoDensity: 1
# bDoIOrderOutput: 0
# bDoSoftOutput: 0
# bDohOutput: 0
# bDoCSound: 0
# nSmooth: 32
# bDoGravity: 1
# dSoft: 0
# dSoftMax: 0
# bPhysicalSoft: 0
# bSoftMaxMul: 1
# dTheta: 0.6
# dTheta2: 0.6
# daSwitchTheta: 0.333333
# iOrder: 4
# bPeriodic: 1
# nReplicas: 1
# dPeriod: 1
# dxPeriod: 1
# dyPeriod: 1
# dzPeriod: 1
# bEwald: 1
# dEwCut: 2.6
# dEwhCut: 2.8
# bComove: 1
# dHubble0: 2.8944
# dOmega0: 0.3
# dLambda: 0.7
# dOmegaRad: 0
# dOmegab: 0
# dQuintess: 0
# dRedTo: 0
# bDynGrowMass: 1
# nGrowMass: 0
# dGrowDeltaM: 0
# dGrowStartT: 0
# dGrowEndT: 1
# bDoGas: 0
# bFastGas: 1
# dFracFastGas: 0.1
# dhMinOverSoft: 0
# dResolveJeans: 0
# bViscosityLimiter: 1
# iViscosityLimiter: 1
# bGeometric: 0
# bGasAdiabatic: 0
# bGasIsothermal: 0
# bGasCooling: 0
# iGasModel: -1
# dMsolUnit: 1
# dKpcUnit: 1000
# ddHonHLimit: 0.1
# dConstAlpha: 1
# dConstBeta: 2
# dConstGamma: 1.66667
# dMeanMolWeight: 1
# dGasConst: 1
# bBulkViscosity: 0
# dMetalDiffusionCoeff: 0
# dThermalDiffusionCoeff: 0
# bConstantDiffusion: 0
# dEtaDiffusion: 0.1
# bSphStep: 0
# bViscosityLimitdt: 0
# dEtaCourant: 0.4
# dEtauDot: 0.25
# nTruncateRung: 0
# bStarForm: 0
# dOverDenMin: 20
# dPhysDenMin: 0.1
# dStarEff: 0.3333
# dInitStarMass: 0
# dMinGasMass: 0
# dMaxStarMass: 0
# dCStar: 0.05
# dTempMax: 15000
# dSoftMin: 1
# dDeltaStarForm: 1e+06
# iStarFormRung: 0
# iRandomSeed: 1
# bFeedBack: 0
# achIMF: Kroupa93
# iNSNIIQuantum: 0
# dESN: 1e+50
# bSmallSNSmooth: 1
# bShortCoolShutoff: 0
# dExtraCoolShutoff: 1
# dMaxGasMass: 3.40282e+38
# bSNTurnOffCooling: 1
# nSmoothFeedback: 64
# dMaxCoolShutoff: 3e+07
# bAGORAFeedback: 0
# bDoExternalGravity: 0
# bBodyForce: 0
# dBodyForceConst: 0
# dCentMass: 1
# bPatch: 0
# dOrbDist: 0
# bCentralBody: 0
# dEqRad: 1
# dJ2: 0
# dJ4: 0
# dJ6: 0
# iRandomSeed: 1
# bStandard: 1
# bDoublePos: 0
# bDoubleVel: 0
# bOverwrite: 1
# bParaRead: 1
# bParaWrite: 1
# nIOProcessor: 0
# achInFile: lambb.00500
# achOutName: lambb.bench
# dExtraStore: 0.01
# dMaxBalance: 1e+10
# dFracLoadBalance: 0.0001
# dDumpFrameStep: -1
# dDumpFrameTime: -1
# iDirector: 1
# bLiveViz: 0
# bUseCkLoopPar: 0
# bStaticTest: 0
# bRandChunks: 1
# iVerbosity: 0
# bVDetails: 0
# nTreePieces: 768
# nPartPerChare: 104976
# nBucket: 12
# nChunks: 1
# nYield: 5
# nCacheDepth: 4
# bPrefetch: 1
# nCacheSize: 100000000
# nDomainDecompose: 3
# dFracNoDomainDecomp: 0
# bConcurrentSph: 1
# iInitDecompBins: 1024
# iOctRefineLevel: 1
# bdoDumpLB: 0
# ilbDumpIteration: 0
# bDoSimulateLB: 0
# RedOut: none
# time redshift TotalEVir TotalE Kinetic Virial Potential TotalECosmo Ethermal Lx Ly Lz Wallclo$
0.333091 -9.10383e-15 0.0368443 0.0154856 0.0124309 0.0244134 0.00305471 0 0 -0.000348538 0.000$
0.333121 -8.68267e-05 0.0368443 0.0154856 0.0124332 0.0244114 0.00305271 2.65155e-07 0 -0.00034$
0.333151 -0.000173642 0.0368429 0.0154856 0.0124354 0.024408 0.0030507 5.30125e-07 0 -0.0003485$
0.333181 -0.000260447 0.0368475 0.0154856 0.0124377 0.0244107 0.00304869 7.94911e-07 0 -0.00034$
0.333211 -0.000347241 0.0368476 0.0154855 0.0124399 0.0244088 0.00304668 1.05951e-06 0 -0.00034$
0.333241 -0.000434024 0.0368423 0.0154855 0.0124422 0.0244014 0.00304466 1.32393e-06 0 -0.00034$
0.333271 -0.000520796 0.0368443 0.0154855 0.0124444 0.0244015 0.00304264 1.58816e-06 0 -0.00034$
0.333301 -0.000607557 0.0368456 0.0154855 0.0124467 0.0244007 0.00304061 1.8522e-06 0 -0.000348$
0.333331 -0.000694308 0.0368354 0.0154855 0.012449 0.0243885 0.00303858 2.11606e-06 0 -0.000348$
0.333361 -0.000781047 0.0368343 0.0154854 0.0124513 0.0243854 0.00303654 2.37973e-06 0 -0.00034$
0.333391 -0.000867775 0.0368264 0.0154854 0.0124536 0.0243755 0.0030345 2.64321e-06 0 -0.000348$

All of the stuff(?) referred to below is in the file **lambb.bench.timings**
--------------------------------------------------------------------------

# Timings for step 1
# Rung Count Grav     uDot     DD	LoadB    TBuild   Adjust   EAdjust  Kick     Drift    C$
    0  1    200.689941 0.000000 2.098292 0.849260 0.970639 0.150351 0.000000 0.241871 1.145327 $
Totals:     200.689941 0.000000 2.098292 0.849260 0.970639 0.150351 0.000000 0.241871 1.145327 $
# Timings for step 2
# Rung Count Grav     uDot     DD	LoadB    TBuild   Adjust   EAdjust  Kick     Drift    C$
    0  1    198.670314 0.000000 2.269882 0.472714 0.908715 0.126663 0.000000 0.265381 1.147505 $
Totals:     198.670314 0.000000 2.269882 0.472714 0.908715 0.126663 0.000000 0.265381 1.147505 $
# Timings for step 3
# Rung Count Grav     uDot     DD	LoadB    TBuild   Adjust   EAdjust  Kick     Drift    C$
    0  1    203.271643 0.000000 2.219240 0.536611 0.891503 0.130672 0.000000 0.246917 1.166819 $
Totals:     203.271643 0.000000 2.219240 0.536611 0.891503 0.130672 0.000000 0.246917 1.166819 $
# Timings for step 4
# Rung Count Grav     uDot     DD	LoadB    TBuild   Adjust   EAdjust  Kick     Drift    C$
    0  1    201.604186 0.000000 2.244677 0.583450 0.887270 0.140222 0.000000 0.268849 1.231807 $
Totals:     201.604186 0.000000 2.244677 0.583450 0.887270 0.140222 0.000000 0.268849 1.231807 $
# Timings for step 5
# Rung Count Grav     uDot     DD	LoadB    TBuild   Adjust   EAdjust  Kick     Drift    C$
    0  1    198.831482 0.000000 2.034553 0.552730 0.945566 0.136693 0.000000 0.233708 1.233304 $
Totals:     198.831482 0.000000 2.034553 0.552730 0.945566 0.136693 0.000000 0.233708 1.233304 $
# Timings for step 6
# Rung Count Grav     uDot     DD	LoadB    TBuild   Adjust   EAdjust  Kick     Drift    C$
    0  1    196.989742 0.000000 2.282848 0.435599 0.911052 0.129800 0.000000 0.280127 1.121345 $
Totals:     196.989742 0.000000 2.282848 0.435599 0.911052 0.129800 0.000000 0.280127 1.121345 $
# Timings for step 7
# Rung Count Grav     uDot     DD	LoadB    TBuild   Adjust   EAdjust  Kick     Drift    C$
    0  1    205.206126 0.000000 2.107830 0.558595 0.892735 0.126135 0.000000 0.289478 1.224870 $
Totals:     205.206126 0.000000 2.107830 0.558595 0.892735 0.126135 0.000000 0.289478 1.224870 $
# Timings for step 8
# Rung Count Grav     uDot     DD	LoadB    TBuild   Adjust   EAdjust  Kick     Drift    C$
    0  1    206.280786 0.000000 2.161517 0.558443 0.866600 0.144327 0.000000 0.279439 1.208543 $
Totals:     206.280786 0.000000 2.161517 0.558443 0.866600 0.144327 0.000000 0.279439 1.208543 $
# Timings for step 9
# Rung Count Grav     uDot     DD	LoadB    TBuild   Adjust   EAdjust  Kick     Drift    C$
    0  1    211.792327 0.000000 2.054724 0.478419 0.904843 0.165151 0.000000 0.266279 1.199472 $
Totals:     211.792327 0.000000 2.054724 0.478419 0.904843 0.165151 0.000000 0.266279 1.199472 $
# Timings for step 10
# Rung Count Grav     uDot     DD	LoadB    TBuild   Adjust   EAdjust  Kick     Drift    C$
    0  1    210.427955 0.000000 2.088583 0.551874 0.948674 0.135678 0.000000 0.254288 1.069740 $
Totals:     210.427955 0.000000 2.088583 0.551874 0.948674 0.135678 0.000000 0.254288 1.069740 $

nano is out of memory![antpitta@comet-ln2 1-changa-lambb]$

[antpitta@comet-ln2 1-changa-lambb]$ logout
There are stopped jobs.
[antpitta@comet-ln2 1-changa-lambb]$ 


All of the stuff(?) referred to below is in the file **lambb.bench.000010.den**
--------------------------------------------------------------------------

80621568
9.6130374471277
1.1232774022076
2.7993749122534
21.135394794319
63.472501674353
970.94040279353
3.6325873844845
14.797099592818
54.815059007031
16.790099193887
14.939210087316
41.813038558686
69.111614789756
378.56862539994
30.608307575793
512.22096046125
369.88751468428
324.56759036718
498.09477044899
483.81554139185
273.86802208213
23.748528787197
34.508040166799
26.954458863064
51.182826177477
495.63654506227
11477.684622123
3.5283199935205
21.510988926408
1172.8467011404
3099.098974208
180.55404757405
82.415785579095
2096.1745682342
8258.4421025554
3421.800322282
5764.3469883749
47539.643005542
6444.7245327802
3319.5344670987
4830.2073276759
6447.4151107315
1682.6374191215
38277.164050027
23604.200373541
35608.998006846
41548.184026348
22076.02557619
14774.578950377
20206.644383357
20380.932242976
"lambb.bench.000010.den" 80621569L, 1299160693C

