-----------
### **MATERIALES**

- 1 resistencia de 
- 1 buzzer
- 1 arduino nano
- cables
- sensor ultrasonido HC-SR04
- pulsador
- 

--------
### **FOTOS**

![[Pasted image 20260405174656.png]]

![[Pasted image 20260405174706.png]]

![[Pasted image 20260405174716.png]]

-----------
### **CODIGO**
```C
byte buzzer = 12;
byte push = 2;
const int trigger = 4;
const int Echo = 3;

bool lpush = false;

int señal;
int deteccion;

void setup()
{
  Serial.begin(9600);
  
  pinMode(buzzer, OUTPUT); //configuracion del buzzer
  pinMode(push, INPUT); //configuracin del pulsador

  pinMode(trigger, OUTPUT);
  pinMode(Echo, INPUT);
}

void loop()
{
  digitalWrite(trigger, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigger, LOW);

  señal = pulseIn(Echo, HIGH);
  lpush = digitalRead(push);
  
  if (señal > 0 && señal < 2000) {
      deteccion = 1; 
  } else {
      deteccion = 0;
  }
   
  if(deteccion == 1 && lpush == LOW){
      while(digitalRead(push) == LOW){
          digitalWrite(buzzer, HIGH);
        }
   }
   else{
       digitalWrite(buzzer, LOW);
   }
}

```
