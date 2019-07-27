# Motivation
To automate detection of growth and change in growth in the incubator, an algorithm for determining the amount of growth in an image has been created.

# Steps
1. Send image feed from incubator to computer.
2. Identify Petri Dish from image feed and create bounding area (rectangle or [[circle|Circle-Detection]]) for Petri dish. 
3. Count # of "Green Pixels" in bounding area.
4. Divide # of Green Pixels in bounding area by # of pixels in bounding area.
5. Track change in area of green pixels in Petri Dish over time.