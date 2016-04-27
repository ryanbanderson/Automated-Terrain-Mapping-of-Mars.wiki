### USER COMMANDS

### NAME
convoltutional_NN.py -- load image data and output image dimensions, train convolutional neural network on image data, and make predictions by loading neural network data and writing image. 

### SYNOPSIS
	Load image data:
		python convolutional_NN.py load testFile.tif trainFile.tif   

	Train convolutional neural network:
		python convolutional_NN.py train testFile.tif trainFile.tif --epochs=25

	Make predictions on input image:
		python convolutional_NN.py predict inputFile.tif

### DESCRIPTION
The Flagstaff Campus of USGS serves the nation, general public, and science community by providing new knowledge about our solar system. Dr. Ryan Anderson at USGS conducts research aimed at allowing us to better understand the origins, evolutions, and history of Mars through geological processes. The aim of the Automated Terrain Mapping of Mars project is to provide USGS with a more efficient approach to map terrains such as valleys, canyons, sinuous ridges, and sand dunes on Mars’ surface. 

We developed a customized software solution that automates the annotation process by taking in an orbital data set (TIFF Image) with a terrain type of interest (e.g., canyons) and apply a neural network that will detect similar terrain in an efficient amount of time. More specifically, the designed computer program will allow human users to automate the task of identifying characteristic terrain types on Mars’ surface by loading HiRISE (i.e. high resolution) images into the system for processing, have the neural network learn to recognize certain terrain types, then produce the results as an image. The key pieces of functionality for the planned system involve pre and post processing of a data set and
using a Machine Learning algorithm to recognize patterns in the input orbital data.	
	
### Input
The input for this project is high resolution compressed images of Mars. For example, when using the load command it takes in two arguments. The first argument after the load command is the name of the testing image followed by the training image with the marked terrains. The predict command is very similar only being followed by the input image you would like to make predictions on. The train command takes in two image arguments and an option. The command has to be followed by the image file names, and then an option (--epochs=25) specifying the number of epochs to train the neural network on. Examples of the commands can be seen in the section above. 
Note: This program assumes that the image files are in the same directory as the .py file when running commands. 

### Options
This project currently only recognizes one general option and one train option. The options are detailed below. 
	
	General options:
		--help 
			Display help text on command line and exit.

	Train options:
		--epochs positive integer
Specify the number of epochs to train the convolutional network on. Must  be used with the train command after the two image arguments. 

### AUTHORS
Implementation by Tsosie Schneider, Jorge Felix-Caudillo, Sean Baquiro, Matthew Enright. NAU faculty mentor was Dr. Maggie Vanderberg and project sponsor was Dr. Ryan Anderson. 
### AVAILABILITY
Source code is available on github for download. Project title Automated Terrain Mapping of Mars.
### COPYRIGHT
The Automated Terrain Mapping of Mars includes code and technology from several other projects. We thank the owners for making their technologies available. 

C++
Python
OpenJpeg
Theano
Boost
Hexagon Geospatial
GDAL
