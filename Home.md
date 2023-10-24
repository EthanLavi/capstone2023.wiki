Welcome to the capstone2023 wiki!

This wiki documents the process of manual data collection, as well as training and exporting the model.

### Manual data collection

Find the script for manually labeling images in labeling/. The script expects a vid.mp4 file in the same directory to parse to still frames. When the program is started, it will launch a GUI which will display every 100 frames of the video, and allow the user to label each frame. Click once to set one cormer of a bounding box, and click again to set the opposite corner. The corresponding classes are displayed in the terminal window, to switch between classes, first select the object, then press the number on your keyboard. the rest of the controls are displayed in the terminal window. After manual image labeling, the images, as well as the bounding box data, will be in the 'outdir2' directory. There also exists a variable, in the python script, to specify the name of the image labeler to append to the output images and labels- be sure to change this variable prior to labeling. 


In the case that you have multiple smaller videos (which we did), there is also a shell script to assist in running the labeling script once for each of the smaller videos. We found this helpful, feel free to modify to your own use case. 

### Model training



### Model exporting


