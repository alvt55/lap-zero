
rollout/ep_rew_mean 
- peaked 800, 100 more than baseline 

train/approx_kl 
- much lower peak 
- peaks and stabilizes around 300k timesteps before baseline
- meaning larger policy updates earlier on 

train/entropy_loss 
- levels out to less entropy loss, more entropic overall 

train/value_loss 
- more consistent, and much smaller value loss, maybe having simplier feature dimensions could make the critic and actor align more in terms of expected rewards 


evaluation results 
- visually drives more consistenly off the grass than the baseline 
- sometimes struggles with very tight turns (e.g 30degrees), but prioritizes going slow and not going off track 

** Ran this exact training pipeline twice to see whether results tend to vary across runs, results were almost identical. 
