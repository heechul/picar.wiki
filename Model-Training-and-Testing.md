## Model Training
For training the model, we use deeptesla (website and github links can be found on the main wiki page).
#### Selecting Data
If not correct, the path used for accessing the datasets can be changed in the params.py file:

    $ data_dir = ... #Replace ... with the path to the datasets directory
If the path is correct, this step can be ignored.
This must also be done for the maximum steering angle of the car:
    
    $ maxAngle = _ #Replace _ with the maximum steering angle
This ensures that all values are accurate for the car being tested.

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

