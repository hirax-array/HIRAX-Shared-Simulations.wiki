The following simulation directories are currently present on Baobab(/srv/beegfs/scratch/users/n/nistanev/***_directory):

1. run_01_2019_a - Devin \
   Large-scale run: 49 elements, 7 pointings, 64 bands

2. run_01_2019_b - Devin \
   Large-scale run: 49 elements, 7 pointings, 64 bands (Difference between #1 and #2 unknown?)

3. run_02_2020_c - Viraj \
   Small-scale run (first attempt): 25 elements, 7 pointings, 32 bands \
   Problem: With number of k_perp bands = 15 (with k_perp varying from 0 to 0.15), there seems to be some problem with the covariance matrix due to ZeroDivisionError probably (singular matrix somewhere)
   **Update**: cora-makesky: nside error: nside=64 instead of nside=256 (incorrect command: cora-makesky --nside=256 --freq ...)

4. run_02_2020_c_2 - Viraj \
   Small-scale run (second attempt): 25 elements, 7 pointings, 32 bands \
   Same as #3 with number of k_perp bands = 10 (with k_perp varying from 0 to 0.10)\
   Problem with the covariance matrix persists
   **Update**: cora-makesky: nside error: nside=64 instead of nside=256 (incorrect command: cora-makesky **--nside=256** --freq ...)

5. run_02_2020_c_3 - Viraj\
   Small-scale run (third attempt): 25 elements, 7 pointings, 32 bands \
   Same as #3 with number of k_perp bands = 10 (with k_perp varying from 0 to 0.10)\
   To tackle the problem with the covariance matrix, the foreground threshold has been decreased from 10 (in the previous runs, #3 and #4) to 3. Also, for the power spectra estimation, the threshold for the first stage of the double-KL transformation is set to 1.
   **Update**: cora-makesky: nside error: nside=64 instead of nside=256 (incorrect command: cora-makesky **--nside=256** --freq ...)

6. run_d_03_03_20 - Viraj\
   Small-scale run: 25 elements, 7 pointings, 32 bands \
   Multiple timestreams (20 total) included in _pipe_params.yaml_ corresponding to different realizations of 21cm sky\
   Aim: To observe the consistency in the power spectra for different realizations of 21cm sky\
   Problems: Run interrupted in between; The problem with the covariance matrix persists\
   **Update**: cora-makesky: nside error: nside=64 instead of nside=256 (incorrect command: cora-makesky **--nside=256** --freq ...)

7. run_e_05_03_2020 - Viraj (**INCOMPLETE**)\
   Large-scale run: 49 elements, 7 pointings, 64 bands\
   Multiple timestreams (20 total) included in _pipe_params.yaml_ corresponding to different realizations of 21cm sky\
   Aim: To present the power spectra plots in the upcoming Sims&Analysis telecon (on 12/03/2020)