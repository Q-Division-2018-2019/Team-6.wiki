# SEED SOWING, WATERING AND MOISTURE SENSING UNIT
### FABRICATION PLAN
Water storage needed a half litre container and in which the electronic pump was needed to be installed.

For seed storage, we needed a small compartment which could store half kg of seeds with a funnel-shaped bottom.

Soil Moisture sensor was also needed to be installed.

### INTERACTION ASPECT
•	Submergible electrical pump installed in the Plastic water container.

•	Plastic container fixed to chassis base through the bent rod.

•	A hole was drilled to make the way for water dispensing pipe.

•	A seed storage unit at the bottom of which the rotating discs were attached was attached to the servo motor.

•	This whole seed storage and the dispensing unit were installed in the chassis base. And a hole was drilled for the seed 
        dispensing pipe.

•	 Moisture sensor was attached to the furrow maker with double-sided tape.

•	A crank mechanism was attached for the seed sowing and water dispensing mechanism.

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

### SEED STORAGE AND SOWING UNIT

![IMG_20190408_170146](https://user-images.githubusercontent.com/46920783/57199101-d1f95000-6f98-11e9-8306-048e86750b14.jpg)

### WATER STORAGE 

![IMG_20190423_162513](https://user-images.githubusercontent.com/46920783/57199146-6368c200-6f99-11e9-852f-40f857dd0a3e.jpg)

### BILL OF MATERIALS
![SPRINT2BOM1](https://user-images.githubusercontent.com/46920783/57200016-b8a9d100-6fa3-11e9-80d1-81a8d11dbc4f.png)

### TESTING 

IN this sprint 2 the bot was able to move the crank slider mechanism and the servo disk to dispense the seeds from the container and move through the channel to reach the soil.same time after the seed is placed,the pump inside the water container gets turned on and water the seed through the same channel.the values of moisture sensor is also collected at the same time. 
the problem we faced was whenever it was digging it would lift the bot up and sometimes makes it unable to move thus we made it to just plce the seed on the soil.
