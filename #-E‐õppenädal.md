# E-õppenädal

mina tegin siis 360 servomootori 

https://www.tinkercad.com/things/6kpsQZbuvta-servo-360-mootor-kontroll-nuppude-abil/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard%2Fdesigns%2Fcircuits

Selle servo mootori sain ma googlest sest tavaline servo ei teinud 360 ara.(vahemalt mina ei saand teda seda tegema)
Siin on link sellele servomootorile.
https://www.tinkercad.com/embed/c1dMEikqegN?editbtn=1

Siin on selle harjutuse code

`#include <Servo.h>
Servo myservo;
int cw=8;
int ccw=4;
void setup(){  
  pinMode(cw,INPUT);
  pinMode(ccw,INPUT);
  myservo.attach(13); 
}
void loop(){
  if(digitalRead(cw) == HIGH){
    myservo.write(-360);
  }
  if(digitalRead(ccw) == HIGH){
    myservo.write(360);
  }else{
    myservo.write(0);
  }
}`

Code kirjutamiseks kasutasin mingit youtube videot kus 
(asendasin 180 sest oli vaja oopis 360 et teeks)
https://www.youtube.com/watch?v=Ngr4hej7Ed0