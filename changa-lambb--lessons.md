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

# Starting ChaNGa version 3.3 commit
# /home/antpitta/Software/changa/ChaNGa lambb.param
# Running on 96 processors/ 96 nodes
# Code compiled: Oct 19 2018 08:21:08
# Charm defines:
# Preprocessor macros: CHANGESOFT COOLING_NONE DIFFUSION RTFORCE VSIGVISC HEXADECAPOLE INTERLIS$
# Key sizes: 8 bytes particle 8 bytes node
# Load balancers: MultistepLB_notopo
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

