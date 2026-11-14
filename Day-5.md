## DAY 5

## 1. Introduction

On Day 3, we continued developing our table-tennis reaction training machine, **ReflexTT**. Our main focus was building the physical structure for the laser sensor system using PVC pipes and working on the electrical wiring. We aimed to bring together the mechanical and electronic parts of the project so that the sensors could eventually detect the movement of a table-tennis ball.

## 2. Building the PVC Pipe Structure

We started by working on the physical structure using PVC pipes. The PVC pipes were used to create a framework for positioning and supporting the laser and LDR sensors.

We focused on arranging the structure so that the sensors could be positioned at the required locations. This was an important step because the accuracy of the detection system depends on the positioning and alignment of the laser and sensors.

The PVC structure helped us create a physical arrangement for the sensor system rather than relying only on a circuit diagram or a planned design.

## 3. Setting Up the Laser Sensor System

After working on the PVC structure, we moved on to the laser sensor setup. The system uses laser light directed towards LDR sensors. When an object passes through the laser beam, the amount of light reaching the corresponding LDR changes.

This change in light intensity can be detected through the ESP32. The readings can then be used by the program to identify when the laser beam has been interrupted.

For ReflexTT, this system is important because it can help us detect the movement of a table-tennis ball during training.

## 4. Working with Eight LDR Sensors

We worked with **eight LDR sensors** for our detection system. These sensors are intended to detect changes in light intensity at different positions.

Using eight sensors allows us to create multiple detection points. This can help us collect more information about the ball's movement as it passes through the sensor setup.

We also considered the positioning of the LDRs in relation to the laser beams. Proper alignment is important because each sensor needs to receive the intended light signal for the system to work reliably.

## 5. Electrical Wiring

Another major part of the day's work was the electrical wiring. We worked on connecting the LDR sensors as part of the ESP32-based detection system.

Each LDR requires an appropriate circuit so that changes in light intensity can be converted into changing voltage readings. These readings can then be interpreted by the ESP32.

We also had to consider the connections between the different components and make sure that the wiring was organised properly. This was important because incorrect or loose connections could affect the sensor readings and make detection unreliable.

## 6. Integration of the Mechanical and Electronic Systems

A key part of the day's progress was working on both the physical structure and the electronic system.

The PVC pipe framework provides the physical support for the laser and LDR arrangement, while the ESP32 and wiring form the electronic detection system.

Bringing these two parts together is an important stage in developing ReflexTT. Both systems need to work together for the machine to detect a ball accurately.

## 7. Challenges and Learning

During the day's work, we focused on understanding how to position the sensors and organise the wiring. We learned that building a working detection system involves more than simply connecting electronic components. The physical arrangement, sensor alignment and electrical connections all play an important role.

We also understood the importance of keeping the structure organised so that future adjustments and testing can be carried out more easily.

## 8. Conclusion

Overall, Day 3 was an important step in the development of ReflexTT. We worked on constructing the laser sensor framework using PVC pipes, setting up the laser arrangement and wiring eight LDR sensors.

This helped us make progress on the physical and electronic foundations of our reaction training machine. Our next focus will be to continue integrating the sensors with the ESP32, test their readings and work towards making the detection system reliable enough for table-tennis ball detection.
