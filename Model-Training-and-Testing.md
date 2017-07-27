## Model Training
For training the model, we use deeptesla (github link can be found on the main wiki page).
#### Selecting Data
If not correct, the path used for accessing the datasets can be changed in the params.py file:

    $ data_dir = ... #Replace ... with the path to the datasets directory
This must also be done for the maximum steering angle of the car to ensure all values are accurate:
    
    $ maxAngle = _ #Replace _ with the maximum steering angle

If either or both of these are already correct, these steps can be ignored.

The datasets that are used for training and validation can also be set in the params.py file, specifically:

     $ epochs['train'] = [...] #Replace ... with dataset numbers 
     $ epochs['val'] = [...] #Replace ... with dataset numbers

Once the data is set, the model can be trained by running:

     $ python train.py

While training two loss values, train loss and val loss, are displayed every ten training steps and show the loss from the training and validation data, respectively. 
Every 100 training steps, the model is saved as a ckpt file which can be found in the models/ directory.

## Model Testing
A visualization of model performance is also possible with deeptesla (Note: OpenCV 3+ is required for this).
#### Selecting videos
Similar to training the model, the specific videos that will be used to test the model must be selected first. This can be done in the run.py file by modifying the line:

     $ epoch_ids = [...] #Replace ... with dataset numbers

Once the videos have been selected, the visualization can be performed by running:

     $ python run.py
This creates a video for each dataset selected, all of which can be found in the output/ directory.

Each video has an overlay that can be used to evaluate model performance and contains the following elements:
* A section that displays various statistics. Currently, it displays the actual and predicted steering angles, the model's error, average error and standard deviation and the time that is takes for the angle to be calculated (in ms).
     * Note: the error, average error, and standard deviation shown are all relative to the maximum steering angle of the car.
* Two steering wheel images, one represents the actual steering angle and the other represents the angle predicted by the model. The second is also colored to show how close it is to the actual steering angle (green = close to actual, red = far from actual).
* A graph depicting the actual and predicted steering angles.

### Training with the Udacity Self-Driving Car Simulator
It is also possible to train the model using data collected from the [Udacity Self-Driving Car Simulator](https://github.com/udacity/self-driving-car-sim). To do this, create a new dataset in the datasets directory (preferably using the naming convention dataset#, where # is an integer value) and use it for storing the data (when prompted by Udacity, navigate to and select the folder you just created). Once the data has been collected, the new dataset should have a directory labeled 'IMG' that contains the frames of the car driving and a file driving_log.csv that contains various statistics about the car's performance. In order to use these with deeptesla, a video must be created from the images in the IMG file. We use [video.py](https://github.com/udacity/CarND-Behavioral-Cloning-P3/blob/master/video.py) from [Udacity's Behavioral Cloning project](https://github.com/udacity/CarND-Behavioral-Cloning-P3), but modify it to create a video compatible with deeptesla (unmodified, the created video would not work with deeptesla). Furthermore, we rename the IMG folder to 'png' and driving_log.csv to 'data.csv'. From the datasets directory, a video can be created with the following command:

	$ python video.py dataset#/png #Replace # with the integer value of the dataset

Note: the python module 'moviepy' is required. It can be installed using pip

        $ pip install moviepy #If this returns a permission denied error, run it again with 'sudo' at the front

This creates a video 'png.mp4' in the folder of the dataset, which should then be renamed to out-mencoder.avi. The final alteration that needs to be made is in the data.csv file. In it, add a row at the top which will be used to label the columns. Namely, the fourth column (column D), should be labeled as 'angle'. The remaining cells can be labeled as the user sees fit, or can even be left blank. As this point, the data collected from Udacity should be usable by deeptesla for training purposes.

###Testing the model with the Udacity Simulator
The trained model can also be tested in the Udacity simulator using the (drive.py)[https://github.com/udacity/CarND-Behavioral-Cloning-P3/blob/master/drive.py] file that is also from the Udacity Behavioral Cloning Project. The file did have to be changed, though, so that it would open and get the predicted angles from the tensorflow model, instead of a Keras model. To test the model, open the Udacity simulator and start it in Autonomous mode. Then, from the deeptesta-directory folder, run the command:

       $ python drive.py

It should then connect to the simulator and the car should start self-driving and the model's performance can be tested.

