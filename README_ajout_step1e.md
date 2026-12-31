<!-- Paste this block into README.md, after the description of Steps 1-5 -->

## Step 1e – Where are the missing landmarks? (why (0,0,0) is masked as NaN)

`Step_1e_missing_zones.ipynb` reads the raw CSVs and maps every (0,0,0) landmark-frame. Figures in `results/missing_zones/`.

- 0.74 % of all landmark-frames are at (0,0,0), concentrated in the feet (RightFoot 6.8 % of recordings, LeftFoot 4.9 %).
- 90 % of these frames belong to landmarks never tracked in the whole recording; the other 10 % are gaps at the start of the recording (median 23 frames). There is no gap in the middle or at the end, so there is never a tracked value on both sides to interpolate from.
- On a real recording (29_3_4_5, RightArm), keeping the zeros creates a speed peak 56× the typical speed and drops the RightArm–RightShoulder correlation from 0.95 to 0.02; smoothing still leaves a 12× peak (r = 0.00); back-filling invents a frozen arm (r = 0.75). Masking as NaN keeps r = 0.95.
