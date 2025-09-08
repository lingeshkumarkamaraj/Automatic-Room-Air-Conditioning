# Automatic Room Air Conditioning using Proteus
###### Designed and simulated an Automatic Room Air Conditioning system using Arduino UNO in Proteus, integrating sensors to count the number of people entering or leaving the room. Based on occupancy, the system automatically controls cooling, with an LCD for status display. This project highlights the use of embedded systems in optimizing energy consumption and providing smart comfort solutions.
---
## Here is the references...

Circuit Connections in Proteus :-

<img src=https://github.com/lingeshkumarkamaraj/Automatic-Room-Air-Conditioning/blob/main/1.png> 
<img src=https://github.com/lingeshkumarkamaraj/Automatic-Room-Air-Conditioning/blob/main/2.png> 
<img src=https://github.com/lingeshkumarkamaraj/Automatic-Room-Air-Conditioning/blob/main/3.png> 
<img src=https://github.com/lingeshkumarkamaraj/Automatic-Room-Air-Conditioning/blob/main/4.png> 

Working :- 

[<img width="300" height="300" src="https://img.icons8.com/color/96/start.png" alt="video"/>](https://youtu.be/v-Vd9Ab6ojA)


---
Code :-
```

#include<LiquidCrystal.h>
LiquidCrystal lcd(13,12,11,10,9,8);
int count = 0;

void setup() {
  lcd.begin(16,2);
  pinMode(7,INPUT);
  pinMode(6,INPUT);
  pinMode(4,OUTPUT);
  pinMode(5,OUTPUT);
}

void loop() {
  int a, b;
  a = digitalRead(7);
  b = digitalRead(6);

  if(a == 1)
  {
    count++;

    if(count >= 10)
    {
      digitalWrite(5,HIGH);
      digitalWrite(4,HIGH);
      delay(100);
    }
    else if(count <= 10 && count >= 5)
    {
      digitalWrite(5,LOW);
      digitalWrite(4,HIGH);
      delay(100);
    }
    else
    {
      digitalWrite(5,LOW);
      digitalWrite(4,LOW);
      delay(100);
    }
  }

  else if(b == 1)
  {
    count--;
    if(count >= 10)
    {
      digitalWrite(5,HIGH);
      digitalWrite(4,HIGH);
      delay(100);
    }
    else if(count <= 10 && count >= 5)
    {
      digitalWrite(5,LOW);
      digitalWrite(4,HIGH);
      delay(100);
    }
    else
    {
      digitalWrite(5,LOW);
      digitalWrite(4,LOW);
      delay(100);
    }
  }

  lcd.print(" ");
  lcd.setCursor(0,0);
  lcd.print("Count = ");
  lcd.print(count);
  delay(100);
}


```
---
[PROTEUS FILE](https://github.com/lingeshkumarkamaraj/Automatic-Room-Air-Conditioning/blob/main/AC%2025.pdsprj)
---
