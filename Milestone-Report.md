# Activity Monitor - Icarus Yellow Milestone Report

## 1 Team Member List and Roles

Matthew Kumar - Machine Learning and Web dashboard Development
Zachary Querengasser - Embedded firmware and interfacing

Matthew will be working on the Machine Learning and Web Dashboard aspect of the activity monitor project. He will work on developing an appropriate training dataset for all activities and using that to train the K Nearest Neighbours algorithm (KNN). He will also developing any code and UI tasks regarding to the dashboard (sending/retrieving data from the dashboard, appropriately displaying the IMU data on the dashboard, etc)

Zachary will be working on the embedded codebase and PC interfacing aspects of the activity monitor project. He will develop/integrate drivers for embedded hardware, implement bluetooth and serial connectivity, as well as a python script to enable PC interfacing. He will also work on other aspects of the project as required.

![IMG_3326](https://user-images.githubusercontent.com/102290667/169431100-02b0771b-328c-46b9-8cec-de002f2d0b5c.jpg)


## 2 Project Overview/Scenario

### 2.1 Description

The Activity Monitor project code name Icarus-Yellow aims to create a Bluetooth sensor node and Supervised Machine Learning based physical activity monitoring and classification system.


### 2.2 Key Performance Indicators

Please see the following 5 Key Performance Indicators which will assist in measuring the success of the project through the development stage

1. Successfully interfacing with the Thingy:52's onboard IMU and DMP
2. Using a Bluetooth and a serial connection to interface with a PC
3. Gathering the training dataset for the KNN algorithm
4. Successfully sending and receiving data from the IMU to the web dashboard
5. Testing the ML algorithm with sample data to classify activities
6. Sensor integration with the Machine Learning algorithm (in real time)
7. Displaying the classification results on the dashboard (in real time)
8. Battery life should be greater than 8 hours
9. Solution is extensible to more sensor nodes

### 2.3 System overview

#### 2.3.1 Block Diagram

![Project Block Diagram](https://user-images.githubusercontent.com/30488306/169282360-1d5e3b10-90e9-4334-ab08-675c40ed3049.png)

#### 3.2.2 Top Level Flowcharts

![Top Level Flowchart](https://user-images.githubusercontent.com/30488306/169280861-79a232f2-95d1-4707-87ed-4df90f83be13.png)

### 2.4 Sensor Integration

This project uses primarily the MPU9250 IMU that is onboard the Thingy:52 which uses a 400 kbaud I2C bus to communicate with the nrf52832 SoC. If it is deemed likely to be beneficial, the onboard LPS22 temperature/pressure sensor and LIS2DH low power accelerometer may also be used. Both of these sensors share the bus with the MPU9250. All sensors include onboard ADCs and all resulting values are stored as signed 16-bit integers that require further processing to give useful values. In the case of the LPS22 and LIS2DH, this processing may be performed automatically by the Zephyr libraries.

### 2.5 Communications

The network protocol selected for this project is Bluetooth Low Energy(BLE), the topology is a Central-Peripheral model. The central node will receive data from the mobile node via GATT notifications. As notifications do not involve acknowledgement and are therefore lower overhead the data rate will depend on the connection strength with lost packets possible at greater ranges.

Given a 200Hz sample rate and at minimum 52 byte packets this will require at least 83 kbaud which, even accounting for overhead, would only require use of BLE's 1M phy.

The central node will connect to a computer via serial port which, allowing for overhead or different encoding methods, will run at 250kbaud.

The computer will then connect to the tago.io dashboard via the internet using HTTPS.

![pmd](https://user-images.githubusercontent.com/30488306/169281838-43e74cb8-d763-4fac-a260-6999905f964f.png)

### 2.6 Algorithms

The algorithm that is being used for this project is the K Nearest Neighbour algorithm. It will be using a classification approach as the goal is to identify the activity that a person is performing

## 6 Equipment

Please see below the list of equipment used during this project

1. Thingy52
2. nrf52840-dongle (for PC interface)
2. Mini Jlink (for flashing/debugging)
3. Laptop/Computer (for displaying the web dashboard)

## 7 Progress

In terms of the progress for machine learning and the web dashboard, the dashboard has been set up and preliminary code has been written for the sending and receiving of data to the dashboard. Furthermore, the KNN code has been written. The next thing in the progress of this is to develop a training dataset for the ML code to classify the activities.

For the embedded firmware and communications, the existing practical code will be used meaning that bluetooth and serial are partially completed. The IMU driver is partially working with some Digital Motion Processor functionality tested as working. Prototype serial connection python code is also working.
