# Activity Monitor - Icarus Yellow Demo Progress

## Design Decisions

### Mobile Node
A library was developed to interface with the MPU9250 IMU and its onboard Digital Motion Processor and was heavily inspired by the Sparkfun MPU9250 DMP library. The driver uses a task to read three axis accelerations, three axis calibrated angular velocities, as well as a 6-axis fused quaternion. This is sent using BLE GATT notifications when connected and subscribed to. The sensor values were constrained to 8-bit two's complement integers as more accuracy than this was not required. In future more resolution could be added with small changes to the HCI protocol.

### Base Node
Practical 2 code was extended to provide a serial interface for the mobile node. The protocol over serial was CSV with a preamble for simplicity, reduced bandwidth, and reduced processing overhead in comparison to JSON. This was deemed acceptable as the structural flexibility of json was not required.

### PC Software
The PC software is where almost all of the processing occurs. frames of 80 incoming samples are scaled and buffered along with their vector magnitudes (ax,ay,az,gx,gy,gz,|A|,|G|). Averages and standard deviations are taken for each sensor value, giving 16 total values. We take the absolute value of the acceleration averages to exploit symmetry and reduce the number of orientations training data must be taken for. Finally we discard the gyroscope averages and the average acceleration magnitude as they are almost always (0,0,0) and 1 respectively. The resulting 12 parameters get fed into the KNN algorithm for classification, and sent to the dashboard.

The reason for this choice of parameters is that a data frame is unlikely to line up with the start of any sinusoidal components of human motion, and thus it would be very difficult to use KNN specifically without simplifying this somehow. In the future a more powerful Machine Learning technique may be used to overcome some of the shortcomings of the current algorithm of which there are many.  Some examples are:
- Sensitivity to position on and orientation with respect to the human body.
- Inability to use timeseries data that contain more information for better classification.
- Ocasional bounce issues when transtioning between states. 

The current KNN training dataset can distinguish sitting, standing, walking, jogging, and rolling (stop drop and roll style), and could probably classify sitting-to-standing and standing-to-sitting transitions, lying on one's side, running, and side-stepping without too much modification. Each activity had to have two data points recorded due to the fact that a thingy:52 can be put on one's pocket in one of four main orientations.

## Dashboard
The dashboard is able to display all of the parameters directly used for classification as well as the classifications themselves in real time. (with a second or so of delay)

## Extensibility

With small changes to the mobile node code to have unique UUIDs, the system may be extended to have multiple mobile nodes active concurrently. As the bluetooth protocol in use is GATT, the dongle is not strictly necessary, and any programmable BLE capable device could be used instead to implement the same functionality. If the interface was changed from connection-based to scan-advertise based this would trivially allow multiple nodes to co-exist.

The pc software is very simple but could be extended to multiple nodes by giving each node its own thread and classifier. The classification dataset is very easy to update only requiring some logged readings which can be taken by running main.py with the appropriate flags. The data that then needs to be extracted for this model is the absolute mean and standard-deviation of all three axes of the accelerometer, gyroscope, acceleration vector magnitude, and angular velocity vector magnitude. The absolute means for the gyroscope axes and the vector magnitude were not used in this model as they were always very close to (0,0,0) and 1 respectively but may be useful for other activities.