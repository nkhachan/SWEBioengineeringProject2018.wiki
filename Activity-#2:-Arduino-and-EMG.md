## Background Information
In this activity we will learn a little about EMG, or Electromyography which is used to monitor the electrical activity in your muscles using electrodes. Muscles are controlled by motor neurons which cause the signals that the EMG method detects. <br>
[[https://backyardbrains.com/experiments/img/flexmuscle2.gif|alt=stuff]]

Naturally this method is used when diagnosing disorders with muscles and nerves that display symptoms like numbness or tingling. Types of EMG include:

**Surface EMG** : This detects signals from the surface via electrodes that are stuck to your skin. We will be using this type of EMG<br>

**Intramuscular EMG** : This detects signals using needle(s) inserted into the muscle.<br>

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

[[https://store-images.s-microsoft.com/image/apps.43938.13510798887551775.4304b217-d411-4397-9963-5d891b68d0f8.a00cd6d9-bdda-424c-ab8a-158ce488bdc8?w=472&h=574&q=60|alt=stuff]]

This is called an IDE, or Integrated Development Environment. IDEs are applications that are used for coding. In this case we will be using the C programming language, with some additional functionality for the Arduino hardware. C is a language that is used often when coding onto hardware. 

