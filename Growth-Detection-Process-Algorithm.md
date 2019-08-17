# Motivation

To automate detection of growth and change in growth in the incubator, an algorithm for determining the amount of growth in an image has been created.

# Steps

1. Send image feed from incubator to computer.
2. Identify Petri Dish from image feed and create bounding area (rectangle or [[circle|Circle-Detection]]) for Petri dish. 
3. Count # of "Green Pixels" in bounding area.
4. Divide # of Green Pixels in bounding area by # of pixels in bounding area.
5. Track change in area of green pixels in Petri Dish over time.

## Notes

Given a raw image, i0, use the Hough circle transformation to isolate the P100 petri dish, crop out the dish, and write the new image, i1, to disk. Filter i1 for colors that are not the color of the petri dish to detect the plant. Count the number of non-zero pixels in the thresholded image to provide a proxy for plant size. Generate the density plot of the filtered image’s color histogram and use the maximum values and area along each channel as a proxy for plant health