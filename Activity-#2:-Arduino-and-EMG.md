## Background Information
In this activity we will learn a little about EMG, or Electromyography which is used to monitor the electrical activity in your muscles using electrodes. Muscles are controlled by motor neurons which cause the signals that the EMG method detects. <br>
[[https://backyardbrains.com/experiments/img/flexmuscle2.gif|alt=stuff]]

Naturally this method is used when diagnosing disorders with muscles and nerves that display symptoms like numbness or tingling. Types of EMG include:

**Surface EMG** : This detects signals from the surface via electrodes that are stuck to your skin. We will be using this type of EMG<br>

**Intramuscular EMG** : This detects signals using needle(s) inserted into the muscle.<br>

## Filtering

As you can imagine, the signals that EMGs work with are incredibly small, and as a result they are susceptible to a great deal of noise, or error. In order to reduce some of the error in our signals, we will filter our signal. The first set of filters that we will deal with filter out noises based on frequency. 

[[http://thesoundwave.weebly.com/uploads/2/2/2/2/2222091/6110689.jpg?419|alt=stuff]]

**High Pass Filters** : Filters out low frequencies, and keeps high frequencies

**Low Pass Filters** : Filters out high frequencies, and keeps low frequencies

Another type of more sophisticated filter is called the BoxCar filter or Moving Average. This filter is a combination of the Low Pass filter above and some smoothing, or averaging to make the signal less erratic. The process looks like the following:

[[https://upload.wikimedia.org/wikipedia/commons/thumb/8/89/Lissage_sg3_anim.gif/400px-Lissage_sg3_anim.gif|alt=stuff]]

## The Activity 

You will be using an Arduino, which is a type of single-board microcontroller. This allows us to convert the signals that your muscles create into numbers that we can plot. We will be putting an additional piece of hardware, called a shield, on the Arduino specifically for reading in muscle signals. 

### Step 1: Gather your materials
Make sure that your bag has all the following materials. The shield should be mounted onto the Arduino.

**Arduino** <br>

A microcontroller that is part of the electronics needed to turn the analog signals into digital numbers. <br>

[[https://cdn-shop.adafruit.com/970x728/50-07.jpg|alt=Other Things]]

**EKG/EMG Shield** <br>

The shield, or attachment for the Arduino microcontroller that allows usage of the arduino for this specific purpose. In our case it is important in amplifying the very "small" signals from our body. <br>

[[https://static.rapidonline.com/catalogueimages/Product/S73-0274P02WL.jpg|alt=stuff]]

**EMG Cables** <br>

These are the wires that we will connect from the shield to the Electrodes. The red and white should be attached across a muscle. The black represents ground or a reference, and is often attached at the tip of your elbow because it has "no signals"

[[https://www.olimex.com/Products/Duino/Shields/SHIELD-EKG-EMG-PRO/images/SHIELD-EKG-EMG-PRO.jpg|alt=stuff]]

**Electrodes**<br>

These are the pads that allow the sampling of signals.<br>

[[https://www.cardiostore.fr/16440-thickbox/lot-de-1000-electrodes-ecg-3m-red-dot-adhesif-conducteur-adultes.jpg|alt=stuff]]
 
### Step 2: Open the EMG code in the Arduino IDE

Go into the following folder : Activity 2:EMG and Arduino/EMG/EMG.ino

You should get a window that looks like this:

[[https://blog.arduino.cc/wp-content/uploads/2016/03/before.png|alt=stuff]]

This is called an IDE, or Integrated Development Environment. IDEs are applications that are used for coding. In this case we will be using the C programming language, with some additional functionality for the Arduino hardware. C is a language that is used often when coding onto hardware. 

Now connect your Arduino to your computer via USB. On the top of the Arduino window click on Tools/Ports. If your arduino is connected you should see a "COM#(Arduino/Genuino 101)" or something like that. Now we need to make sure that our IDE is prepared to communicate with our Arduino. Go to Tools/Board/Boards Manager. In the "Filter your Search" bar type "Intel Curie Boards". Check to see if it is installed, if not please go ahead and install it. 

After that is done, click on Tools/Board. The one that is selected should be at the very bottom of the list under the words "Intel Curie Board"

Now you are ready to give the board instructions to read the EMG signals. Click on the upload button to upload onto the Arduino. 

[[http://house4u.com.ua/photos/solar-controller/en/arduino-upload.gif|alt=stuff]]

This might be an annoying process, but wait about 10 seconds to be totally safe. After this time open the Serial monitor:

[[https://punchthrough.github.io/bean-docs/_assets/images/guides/features/virtual-serial/sm-button.png|alt=stuff]]

You should see a bunch of numbers scrolling pretty fast. The first column is the actual EMG signal. Put the sticky electrodes onto your arm in the way described in the materials section. Connect the electrodes to the Arduino using the cable. You should see that the numbers get a bit bigger if you flex your muscles. 

Obviously its pretty hard to understand what is going on when all you see are numbers. So now we are going to try plotting it. At this point, click on the Windows button again and find the application "Spyder" Open this application. 

When inside the application, open the File HPLPFilters.py inside the folder for Activity 2. There are no changes that need to be made to this code. If you have opened the serial monitor, close it and reupload the code onto the Arduino. After it is uploaded, run the python code in Spyder and fill in any file name. You should see a set of graphs. What can you tell about each of them and does it match what you would expect given what each filter does? Which filters look like they help more?

Try the same with the OtherFilters.py file which has the 