
rollout/ep_rew_mean 
- peaked 800, 100 more than baseline 

train/approx_kl 
- much lower 
- much more fluctuations 

train/entropy_loss 
- similar to approx_kl, no major jump at 500k 

train/value_loss 
- consistent value loss after 200k timesteps 


evaluation results 
- visually drives more consistenly off the grass than the baseline 
- sometimes struggles with very tight turns (e.g 30degrees), but prioritizes going slow and not going off track 

** Ran this exact training pipeline twice to see whether results tend to vary across runs, results were almost identical. 
