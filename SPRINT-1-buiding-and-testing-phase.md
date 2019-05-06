# **MOVEMENT UNIT**

## FABRICATION PLAN

We planned to use foam high-density foam sheet for the base of the chassis, to which the wheel attachment will be aided by L-clamps. A number of holes needed to be drilled. In the end, the furrow maker and furrow closer were to be attached.

## INTEGRATION ASPECT DETAILS

•	Cutting of high-density foam sheet into desired dimension i.e 30 X 40
•	Drilling holes for fabrication.
•	Installing L-clamps for DC motors’ alignment.
•	Fixing dc motors to L-clamps.
•	Fixing wheels to the DC Motor Shaft.
•	Cutting and bending of sheet metal to the required shape to make furrow maker and furrow closer.
•	Installing make furrow maker and furrow closer to chassis.
•	Connecting wires of DC motor to motor drivers.

## PROGRAM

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
    }
    void loop()
    {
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

![IMG_20190404_195200](https://user-images.githubusercontent.com/46920783/57199291-e8a0a680-6f9a-11e9-8f54-bd1dce895889.jpg)

### BILL OF MATERIALS
![SPRINT1BOM1](https://user-images.githubusercontent.com/46920783/57199996-71bbdb80-6fa3-11e9-863f-10dacc83bb06.png)

### TESTING
In this sprint 1 the bot could able to move forward,backward,right,left.depending on the command sent from bluetooth. 

