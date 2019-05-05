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

{ pinMode(2,OUTPUT);//23 front right

  pinMode(3,OUTPUT);

  pinMode(4,OUTPUT);//45 front left

  pinMode(5,OUTPUT);

  pinMode(6,OUTPUT);//67 back right

  pinMode(7,OUTPUT);

  pinMode(8,OUTPUT);//89 back left

  pinMode(9,OUTPUT);

  pinMode(11,OUTPUT);//pump

  pinMode(12,OUTPUT);//relay

  pinMode(trigPin, OUTPUT);

  pinMode(echoPin, INPUT);

  pinMode(22,OUTPUT);//buzzer

  myservo.attach(10);//servo

  Serial.begin(9600);




