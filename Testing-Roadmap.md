# Testing

> meeting from 19 July 2018


### 1. Testing the post-processing Pipeline

Test loading, injecting, algos, SNR map generation *at the same time* with the following pipeline:

- load test cube
- inject 1 very bright FC
- run algos (LLSG, CADI, PCA, NMF, LOCI, andromeda)
- create S/N map
- run detection + verify position with injection (~ brightest pixel)

### 2. Low-level image processing

- [ ] image/cube shifting, rotation, ...
- [ ] image filtering
- [ ] image fitting

### 3. High-level image processing

- [x] Re-centering
- [ ] Bad frames
- [ ] pixel resampling

### 4. ROC Curves

- [ ] ...