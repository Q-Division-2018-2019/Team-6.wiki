# BLUETOOTH CONNECTION UNIT

### FABRICATION PLAN
Connection of individal components with bluetooth module and laying out the wire on the base of bot .

### INTERACTION ASPECTS
The commands are sent to microcontroller via bluetooth module like 1,2,3,4 characters for movement.


![IMG_20190423_162507](https://user-images.githubusercontent.com/46920783/57199232-6617e700-6f9a-11e9-8d93-cb4fa57fb722.jpg)

### ANDROID APP

![IMG_20190505_214324](https://user-images.githubusercontent.com/46920783/57197010-c8172300-6f7f-11e9-9eec-3d46f0a635f0.jpg)
### CIRCUIT CONNECTIONS
![seedsowingcircuit](https://user-images.githubusercontent.com/46920783/57199872-e857d980-6fa1-11e9-8b47-c060cdd75594.png)


### PROGRAM

 #include <Servo.h>
    #define trigPin 24
    #define echoPin 25
    Servo myservo; 
    int sensorpin = A0;
    int sensorvalue = 0;
    int percentage = 0;
    int pos = 0;
    char data;
    int i=0;

    void setup()
    {  
      pinMode(2,OUTPUT);
      pinMode(3,OUTPUT);
      pinMode(4,OUTPUT);
      pinMode(5,OUTPUT);
      pinMode(6,OUTPUT);
      pinMode(7,OUTPUT);
      pinMode(8,OUTPUT);
      pinMode(9,OUTPUT);
      pinMode(11,OUTPUT);
      pinMode(12,OUTPUT);
      pinMode(trigPin, OUTPUT);
      pinMode(echoPin, INPUT);
      pinMode(22,OUTPUT);
      myservo.attach(10);
      Serial.begin(9600);
     }
     void loop()
      {
       float duration, distance;
       digitalWrite(trigPin, LOW); 
       delayMicroseconds(2);
       digitalWrite(trigPin, HIGH);
       delayMicroseconds(10);
       digitalWrite(trigPin, LOW);
       duration = pulseIn(echoPin, HIGH);
       distance = (duration / 2) * 0.0344;
       Serial.print("Distance = ");
       Serial.print(distance);
       Serial.println(" cm");
       Serial.print("*d"+String(distance)+"*");
       sensorvalue = analogRead(sensorpin);
       Serial.print("analog Value = ");
       Serial.print(sensorvalue);
       percentage = map(sensorvalue, 1023,200,0,100);
       Serial.print("\npercentage = ");
       Serial.print(percentage);
       Serial.print("%");
       Serial.print("*m"+String(percentage)+"*");
      
if(Serial.available())
  {
   data=Serial.read();

   if(data=='S')
    {
     for(i=0;i<2;i++)
    {
     digitalWrite(12,HIGH);
     delay(1750);
     digitalWrite(12,LOW);
    } 

      for (pos = 0; pos <= 90; pos += 1) { 
      myservo.write(pos);              
      delay(10);                       
  }

  for (pos = 90; pos >= 0; pos -= 1) { 
    myservo.write(pos);              
    delay(10);                      
  }
 
    digitalWrite(2,LOW);
      digitalWrite(3,HIGH);
      digitalWrite(4,HIGH);
      digitalWrite(5,LOW);
      digitalWrite(6,LOW);
      digitalWrite(7,HIGH);
      digitalWrite(8,HIGH);
      digitalWrite(9,LOW);
      delay(200);
      digitalWrite(2,HIGH);
      digitalWrite(3,LOW);
      digitalWrite(4,LOW);
      digitalWrite(5,HIGH);
      digitalWrite(6,HIGH);
      digitalWrite(7,LOW);
      digitalWrite(8,LOW);
      digitalWrite(9,HIGH);
      delay(200);
      digitalWrite(2,LOW);
      digitalWrite(3,LOW);
      digitalWrite(4,LOW);
      digitalWrite(5,LOW);
      digitalWrite(6,LOW);
      digitalWrite(7,LOW);
      digitalWrite(8,LOW);
      digitalWrite(9,LOW);
      
      
    }

    else if(data=='W'&&percentage<10)
     for(i=0;i<1;i++)
        {
         digitalWrite(12,HIGH);
         delay(1750);
      digitalWrite(12,LOW);
        } 

  if(data=='2'&&distance>25)
    {
      digitalWrite(2,LOW);
      digitalWrite(3,HIGH);
      digitalWrite(4,HIGH);
      digitalWrite(5,LOW);
      digitalWrite(6,LOW);
      digitalWrite(7,HIGH);
      digitalWrite(8,HIGH);
      digitalWrite(9,LOW);
    }
    
     else if(data=='3')
    {
      digitalWrite(2,LOW);
      digitalWrite(3,HIGH);
      digitalWrite(4,LOW);
      digitalWrite(5,HIGH);
      digitalWrite(6,LOW);
      digitalWrite(7,HIGH);
      digitalWrite(8,LOW);
      digitalWrite(9,HIGH);
    }
    else if(data=='4')
    {
      digitalWrite(2,HIGH);
      digitalWrite(3,LOW);
      digitalWrite(4,LOW);
      digitalWrite(5,HIGH);
      digitalWrite(6,HIGH);
      digitalWrite(7,LOW);
      digitalWrite(8,LOW);
      digitalWrite(9,HIGH);
    }
    else if(data=='A')
    {
      for(i=0;i<=2;i++)
    {
      digitalWrite(2,LOW);
      digitalWrite(3,HIGH);
      digitalWrite(4,HIGH);
      digitalWrite(5,LOW);
      digitalWrite(6,LOW);
      digitalWrite(7,HIGH);
      digitalWrite(8,HIGH);
      digitalWrite(9,LOW);
      delay(1000);
      digitalWrite(2,LOW);
      digitalWrite(3,LOW);
      digitalWrite(4,LOW);
      digitalWrite(5,LOW);
      digitalWrite(6,LOW);
      digitalWrite(7,LOW);
      digitalWrite(8,LOW);
      digitalWrite(9,LOW);
      digitalWrite(11,LOW);
      delay(1000);
      for(i=0;i<2;i++)
       {
        digitalWrite(12,HIGH);
        delay(1750);
        digitalWrite(12,LOW);
       } 
      for (pos = 0; pos <= 90; pos += 1) {
    myservo.write(pos);              
    delay(10);                       
       }
    for (pos = 90; pos >= 0; pos -= 1) { 
    myservo.write(pos);              
    delay(10);                       
       }
       }
    }
  
    else
    {
      digitalWrite(2,LOW);
      digitalWrite(3,LOW);
      digitalWrite(4,LOW);
      digitalWrite(5,LOW);
      digitalWrite(6,LOW);
      digitalWrite(7,LOW);
      digitalWrite(8,LOW);
      digitalWrite(9,LOW);
      digitalWrite(11,LOW);
    }
  }



![IMG_20190504_123411](https://user-images.githubusercontent.com/46920783/57199499-2acae780-6f9d-11e9-8827-d3ebd3c20aeb.jpg)

### TESTING

In this last sprint 3 all the working part was linked to mobile app via bluetooth thus was able to send moisture parcentage values and displayed on screen and it was able to receive the commands from the app for movement,seed sowing watering. 

