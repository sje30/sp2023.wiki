
# Reading in an image into R

You may use an external package, like 'png' or 'imager', to read in a bitmap image for testing your image compression.

# Which steps to include for image compression?

There are several steps outlined in Figure 1 of Amerijckx et al for image compression.  I suggest you focus on the Kohonen network section, and not go into the subsequent elements (e.g. differential coder) to further compress the codebook information.  This means that your compression won't be as optimal compared to the Amerijckx paper, but you should still be able to make a fair comparison with SVD.
