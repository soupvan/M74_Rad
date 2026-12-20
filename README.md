# # M74 in Hα and Sloan g'

Group project for my Observational Astrophysics class at the University of Maryland in fall 2026, taught by Dr. Melissa Hayes-Gehrke.

For this project, we imaged the spiral galaxy M74 in two filters to see if it looks larger in Hα than in Sloan g'. Hα traces young, massive stars, while Sloan g' traces the galaxy's overall starlight. If M74 is growing from the inside out, its Hα emission should extend farther from the center than its Sloan g' light.

The images were taken by other students in the class with the 14-inch telescope at the UMD Observatory over two nights.

## What the code does

- Makes the master bias, dark, and flat frames and calibrates each image (imagalin.py)
- Lines up the images by matching stars, then median-combines them (imagalin.py)
- Subtracts the sky background and corrects for the quantum efficiency of each filter (aperture.py)
- Measures how the flux changes with distance from the center of the galaxy (aperture.py)

## Results

The Sloan g' flux turned over at about 4 to 7 kpc from the center, while the Hα flux was still rising at about 11 kpc, which was the largest radius we measured. This is consistent with our hypothesis, but the values depend on which part of the sky we used for the background.

Our results were also limited by moonlight on one of the nights, foreground stars that we didn't mask, and a field of view that doesn't contain the whole galaxy.

## Used

- Python (Google Colab)
- NumPy
- SciPy
- Matplotlib
- Astropy
- sep
- astroalign
- scikit-image

The image files aren't in this repository. To run the code, you need to change the folder paths to wherever your images are saved.

Gemini was used to help with some of the coding.
