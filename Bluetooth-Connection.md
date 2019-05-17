To establish a wireless connection between the Arduino and PC I used the HC-05 Serial Port Protocol bluetooth module. It is capable of being set as either a Master or Slave and communicates with the Arduino using Serial Communication.

Below is a simple bit of code used to test the connection and control an LED.

```
#define ledPin 13
int state = 0;


void setup() {
  pinMode(ledPin,OUTPUT);
  digitalWrite(ledPin, LOW);
  Serial.begin(9600);
  Serial.println("Would you like me to turn on the lights?");
  Serial.println("Press '1' for yes");
  Serial.println("Press '0' for no");
  Serial.println("------------------");
  

}

void loop() {
  if(Serial.available() > 0){
  state = Serial.read();
  }
  if (state == '0') {
    digitalWrite(ledPin,LOW);
    Serial.println("Lights Off");
    state = 0;
  }
  else if (state == '1'){
    digitalWrite(ledPin,HIGH);
    Serial.println("Lights On");
    
  }
  state = 0;
}
```
![HC-05 pin assignment](https://github.com/armstrm5/ECE387_Final/blob/master/HC-05%20Pin%20Assignments.JPG)
