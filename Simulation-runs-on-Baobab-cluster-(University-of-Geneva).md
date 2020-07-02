**NOT UP-TO-DATE**

The following simulation directories are currently present on Baobab(/srv/beegfs/scratch/users/n/nistanev/***_directory):

1. 1. run_01_2019_a - Devin \
      Large-scale run: 49 elements, 7 pointings, 64 bands

   2. run_01_2019_b - Devin \
      Large-scale run: 49 elements, 7 pointings, 64 bands (Difference between #i and #ii unknown?)

2. 1. run_02_2020_c - Viraj \
      Small-scale run (first attempt): 25 elements, 7 pointings, 32 bands \
      Problem: With number of k_perp bands = 15 (with k_perp varying from 0 to 0.15), there seems to be some problem with the covariance matrix due to ZeroDivisionError probably (singular matrix somewhere)
      **Update**: cora-makesky: nside error: nside=64 instead of nside=256 (incorrect command: cora-makesky --nside=256 --freq ...)

   2. run_02_2020_c_2 - Viraj \
      Small-scale run (second attempt): 25 elements, 7 pointings, 32 bands \
      Same as #3 with number of k_perp bands = 10 (with k_perp varying from 0 to 0.10)\
      Problem with the covariance matrix persists
      **Update**: cora-makesky: nside error: nside=64 instead of nside=256 (incorrect command: cora-makesky **--nside=256** --freq ...)

   3. run_02_2020_c_3 - Viraj\
      Small-scale run (third attempt): 25 elements, 7 pointings, 32 bands \
      Same as #i with number of k_perp bands = 10 (with k_perp varying from 0 to 0.10)\
      To tackle the problem with the covariance matrix, the foreground threshold has been decreased from 10 (in the previous runs, #3 and #4) to 3. Also, for the power spectra estimation, the threshold for the first stage of the double-KL transformation is set to 1.
      **Update**: cora-makesky: nside error: nside=64 instead of nside=256 (incorrect command: cora-makesky **--nside=256** --freq ...)

   4. run_02_2020_c_4 - Viraj\
      Same as #ii

   5. run_02_2020_c_5 - Viraj\
      Same as #ii 
      The redundancy boost increased from 20 to 40 for full sensitivity for a lower number of array elements (5)
      mmax limited to 300 instead of 400

   6. run_02_2020_c_6 - Devin (on hippo) and Viraj\
      Double KL transformation with threshold=5 and  foreground_threshold=10
      Power spectrum estimation with threshold=1 and fg_threshold=10
      Redundancy_boost=20
      mmax = 400
      **Update**: Lower number of bins for k_par direction, num=15 (instead of num=30)

   7. run_03_2020_c_7 - Viraj\
      Double KL transformation with threshold=5 and  foreground_threshold=10
      Power spectrum estimation with threshold=1 and fg_threshold=10
      k_par num=15
      **Update**: Redundancy_boost=40; mmax=300
      
3. 1. run_d_03_03_20 - Viraj\
      Small-scale run: 25 elements, 7 pointings, 32 bands \
      Multiple timestreams (20 total) included in _pipe_params.yaml_ corresponding to different realizations of 21cm sky\
      Aim: To observe the consistency in the power spectra for different realizations of 21cm sky\
      Problems: Run interrupted in between; The problem with the covariance matrix persists\
      **Update**: cora-makesky: nside error: nside=64 instead of nside=256 (incorrect command: cora-makesky **--nside=256** --freq ...)\
      **Update2**: There was nothing wrong with cora-makesky command

   2. run_d_03_03_20_2 - Viraj\
      Small-scale run: 25 elements, 7 pointings, 32 bands \
      Multiple timestreams (20 total) included in _pipe_params.yaml_ corresponding to different realizations of 21cm sky\
      The problem with the covariance matrix persists\
      
   3. run_d_23_03_20 - Viraj\
      Small-scale run: 25 elements, 7 pointings, 32 bands \
      Multiple timestreams (20 total) included in _pipe_params.yaml_ corresponding to different realizations of 21cm sky\
      Lower number of bins in k_par direction, num=15


4. 1. run_e_05_03_2020 - Viraj\
      Large-scale run: 49 elements, 7 pointings, 64 bands\
      Multiple timestreams (20 total) included in _pipe_params.yaml_ corresponding to different realizations of 21cm sky\
      Aim: To present the power spectra plots in the upcoming Sims&Analysis telecon (on 12/03/2020)\
      Problems: Not completed due to file-system problems with the $(SCRATCH) space

   2. run_e_16_03_2020 - Viraj\
      Same as #i \
      Attempt to run in the home directory\
      Problem: Too slow, canceled 

   3. run_e_23_03_2020 - Viraj\
      Same as #i \
      **Update**: Attempt to run in $(SCRATCH) space again; hopefully, the problems in Baobab are solved\
      Result: No problem with scratch, but 20 timestreams too many for the 4-00:00:00 time limit on the cluster (only 12 completed)

5. 1. run_f_09_04_2020 - Viraj\
      Small-scale run: 25 elements, 7 pointings, 32 bands \
      Single time-stream \
      Multiple KL modes: ['dk_5thresh_fg_10thresh', 'dk_5thresh_fg_100thresh', 'dk_5thresh_fg_1000thresh', 'dk_10thresh_fg_100thresh', 'dk_1thresh_fg_100thresh', 'kl_0thresh_nofg', 'kl_1thresh_nofg', 'kl_5thresh_nofg', 'kl_10thresh_nofg']\
      Power spectrum estimation with threshold=1\
      **USING GAUSSIAN BEAM** 

   2. run_f_16_04_2020 - Viraj\
      Small-scale run: 25 elements, 7 pointings, 32 bands \
      Single time-stream \
      Multiple KL modes: ['dk_5thresh_fg_10thresh', 'dk_5thresh_fg_100thresh', 'dk_5thresh_fg_1000thresh', 'dk_10thresh_fg_100thresh', 'dk_1thresh_fg_100thresh', 'kl_0thresh_nofg', 'kl_1thresh_nofg', 'kl_5thresh_nofg', 'kl_10thresh_nofg']\
      Power spectrum estimation with threshold=1\
      **USING CST BEAM** 
