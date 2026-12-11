## OneDrive link to FITS files: https://kansas-my.sharepoint.com/:f:/g/personal/p600b158_home_ku_edu/IgBG0WMPZSt4TJ2RuHC6PL3QAeowVFvEpF3tCPeDG5EjYDk?e=BpMh5w
## Steps to re-run the analysis:
2. **Put the seven FITS files in one folder** on your computer.
3. **Set the data path.** In the first code cell, edit this line to your folder:
   '''python
   datadir = '/path/to/your/folder'
   '''
   (The notebook was written with '/Users/priyabhakta/ASTR596/Data'. This is the only path you need to change.)
4. **Run all cells from top to bottom** (Kernel → Restart & Run All). 

## What the notebook does (in order)
1. Rotates and trims each image, and turns the empty zero padding into NaN.
2. Measures and subtracts the sky from four corner boxes.
3. Sets starting ellipses (from ds9) and fits elliptical isophotes with 'photutils'.
4. Builds radial profiles and curves of growth in rings of a fixed ellipse.
5. Fits an exponential disk plus a Sérsic bulge to each profile and computes the face-on μ0 and its error.
6. Computes the sample statistics (mean, scatter, χ² test, leave-one-out) and the final plot.

## Outputs
1. The notebook writes intermediate images ('*_rotated_trimmed.fits', '*bsub.fits') into the data folder.
2. The figures and the statistics table in the paper come from the last sections of the notebook.

## Notes
1. NGC 628 needs special handling for the centre and a bright star. This is already built into the code.
2. The notebook was run with: Python 3.x, numpy, scipy, matplotlib, astropy, photutils (don't forget to add your versions with 'pip').

## Authors
Disha Chakraborty and Priya Bhakta, ASTR 596, University of Kansas, Fall 2026.
