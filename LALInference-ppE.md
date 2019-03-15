## Using LALInference to test General Relativity

**Q. How are ppN parameters handled in LALInference, i.e.:**
1. How are they sampled? What sampling priors are available?,
1. Where (in code) are ppN terms applied to GR-based waveform templates?
1. What will be the cleanest way (in code) to add support for ppE parameters?


## Test LALInfernce runs (submitted on 06/03/2019):
1. Run on GW170814 on CIT
   1. [dchi0](https://ldas-jobs.ligo.caltech.edu/~anuradha.gupta/ppe_capability_test/pe_runs/test_runs/050319/dchi0/1186741861.53-0/V1H1L1/posplots.html) [(config.ini)](https://ldas-jobs.ligo.caltech.edu/~anuradha.gupta/ppe_capability_test/pe_runs/test_runs/050319/dchi0/config.ini)
   1. [dchi0 and dbeta3](https://ldas-jobs.ligo.caltech.edu/~anuradha.gupta/ppe_capability_test/pe_runs/test_runs/050319/dchi0_dbeta3/1186741861.53-0/V1H1L1/posplots.html) [(config.ini)](https://ldas-jobs.ligo.caltech.edu/~anuradha.gupta/ppe_capability_test/pe_runs/test_runs/050319/dchi0_dbeta3/config.ini)
   1. [dchi0, dbeta3, dalpha2, dalpha3](https://ldas-jobs.ligo.caltech.edu/~anuradha.gupta/ppe_capability_test/pe_runs/test_runs/050319/dchi0_dbeta3_dalpha2_dalpha3/1186741861.53-0/V1H1L1/posplots.html) [(config.ini)](https://ldas-jobs.ligo.caltech.edu/~anuradha.gupta/ppe_capability_test/pe_runs/test_runs/050319/dchi0_dbeta3_dalpha2_dalpha3/config.ini)
   1. [The comparison is here](https://ldas-jobs.ligo.caltech.edu/~anuradha.gupta/ppe_capability_test/pe_runs/test_runs/050319/comparison/)