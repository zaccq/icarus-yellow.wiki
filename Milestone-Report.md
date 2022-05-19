# Activity Monitor - Icarus Yellow Milestone Report

## 1 Team Member List and Roles

Matthew Kumar - Machine Learning and Web dashboard Development
Zachary Querengasser - Embedded firmware and interfacing

Matthew will be working on the Machine Learning and Web Dashboard aspect of the activity monitor project. He will work on developing an appropriate training dataset for all activities and using that to train the K Nearest Neighbours algorithm (KNN). He will also developing any code and UI tasks regarding to the dashboard (sending/retrieving data from the dashboard, appropriately displaying the IMU data on the dashboard, etc)

Zachary will be working on the embedded codebase and PC interfacing aspects of the activity monitor project. He will develop/integrate drivers for embedded hardware, implement bluetooth and serial connectivity, as well as a python script to enable PC interfacing. He will also work on other aspects of the project as required.

* Team Photo*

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

* Block diagram(s)*

```mermaid
graph TD
    Base([Base Start]) --> BA(Scan)
    BA --> |Correct UUID| BB(Connect)
    BB --> BC(Discover)
    BC --> |GATT Attrs found| BD(Subscribe)
    BD --> BE(Wait for messages)
    BE --> |Msg Recv| BF(Relay data</br> to PC)
    BF --> BE
    B_DC([Mobile Conn Lost]) --> BA(Scan)

    Mobile([Mobile Start]) --> |Device found| MA(Init Sensors)
    M_DC([Base Conn Lost]) --> MB(Advertise)
    MA --> MB
    MB --> |Conn req| MC(Connect)
    MC --> |Notify Req| MD(Enable Notifications)
    MD --> ME(Wait for sensor data)
    ME --> |Sensor data| MF(Notify base)
    MF --> ME
```

### 2.4 Sensor Integration

### 2.5 Communications

The network protocol selected for this project is Bluetooth Low Energy(BLE), the topology is a Central-Peripheral model. The central node will receive data from the mobile node via GATT notifications. As notifications do not involve acknowledgement and are therefore lower overhead the data rate will depend on the connection strength with lost packets possible at greater ranges.

Given a 200Hz sample rate and at minimum 52 byte packets this will require at least 83 kbaud which, even accounting for overhead, would only require use of BLE's 1M phy.

The central node will connect to a computer via serial port which, allowing for overhead or different encoding methods, will run at 250kbaud.

The computer will then connect to the tago.io dashboard via the internet using HTTPS.

```mermaid
sequenceDiagram
    participant Mobile
    participant Base
    participant PC
    participant Dashboard

    loop Connection
        Mobile ->> Base: Advertisement
        Base ->> Mobile: Scan Request
        Mobile ->> Base: EIR Response
        Base ->> Mobile: Connection Request
        Mobile ->> Base: Connection Accept
    end

    loop Discovery
        Base ->> Mobile: Discovery request
        Mobile ->> Base: Discovery response
        Base ->> Mobile: Notification Subscribe
        Mobile ->> Base: Notification Accept
    end

    loop Main
        Mobile ->> Base: IMU readings notification
        Base ->> PC: IMU readings
        PC ->> Dashboard: IMU readings
        PC ->> Dashboard: Activity Classification
    end
```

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
