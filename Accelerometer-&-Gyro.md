## **MPU 6050**
This particular chip is an embedded system in and of itself consisting of both an accelerometer, gyroscope, digital motion processor and temperature sensor. The digital motion processor (DMP) processes teh values retrieved from the accelerometer and gyroscope to give accurate 3D values. I did not make use of the temperature function.

![MPU 6050](https://github.com/armstrm5/ECE387_Final/blob/master/Images/MPU6050%20pin.JPG)

### **Accelerometer**
Accelerometers work on the principle of piezo electric effect. The best depiction of this effect, I have heard is to imagine a cuboidal box, having a small ball inside of it. The walls of this box are made from piezo electric crystals. Whenever you tilt the box, the ball is forced move in that direction and collide with that wall. The collision create electrical currents. Having six total walls within the cuboid (or three opposite pairs) allows the device to take measurements corresponding to the X, Y and Z axes in 3D space.

### **Gyroscope**
Gyroscopes work on the principle of coriolis acceleration. Imagining a fork-like structure that is constantly moving back and forth. This fork is held in place by piezo electric crystals. When you try to tilt the arrangement, the crystals experience a force in that direction form the inertia of the fork. The crystals can then produce a current in consensus with the piezo electric effect, and the value can be refined by the arduino.

### **Math**
The MPU 6050 initally gives Quaternion angle values (set of values that extend complex numbers as they relate to three dimensional axes). These may be convenient for some, but dealing with them in such high capacity would be frustrating. SO I converted them to Euler angles using  this C program
```
Static void toEulerAngle(const Quaterniond& q, double& roll, double& pitch, double& yaw)
{
	// roll (x-axis rotation)
	double sinr_cosp = +2.0 * (q.w() * q.x() + q.y() * q.z());
	double cosr_cosp = +1.0 - 2.0 * (q.x() * q.x() + q.y() * q.y());
	roll = atan2(sinr_cosp, cosr_cosp);

	// pitch (y-axis rotation)
	double sinp = +2.0 * (q.w() * q.y() - q.z() * q.x());
	if (fabs(sinp) >= 1)
		pitch = copysign(M_PI / 2, sinp); // use 90 degrees if out of range
	else
		pitch = asin(sinp);

	// yaw (z-axis rotation)
	double siny_cosp = +2.0 * (q.w() * q.z() + q.x() * q.y());
	double cosy_cosp = +1.0 - 2.0 * (q.y() * q.y() + q.z() * q.z());  
	yaw = atan2(siny_cosp, cosy_cosp);
}
}
```
In the source code, I referenced Yaw Pitch and Roll. This is just common syntax for axis rotation.
![YPR](https://github.com/armstrm5/ECE387_Final/blob/master/Images/Pitch_roll_yaw.JPG)
