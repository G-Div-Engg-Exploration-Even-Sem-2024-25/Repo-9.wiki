
![WhatsApp Image 2025-06-18 at 18 43 55_28617737](https://github.com/user-attachments/assets/9c44dd6c-26a9-4d68-aae7-90628f7e6fba)






const int irSensorPin = 3;   
const int relayIN1 = 8;      
const int relayIN2 = 9;      

void setup() {
  
  Serial.begin(9600);

  
  pinMode(irSensorPin, INPUT);
  pinMode(relayIN1, OUTPUT);
  pinMode(relayIN2, OUTPUT);

  
  digitalWrite(relayIN1, HIGH);
  digitalWrite(relayIN2, HIGH);
}

void loop() {
  
  int irValue = digitalRead(irSensorPin);
  Serial.print("IR Sensor Value: ");
  Serial.println(irValue);

  
  if (irValue == HIGH) {
   
    digitalWrite(relayIN1, LOW);
    digitalWrite(relayIN2, LOW);
  } else {
   
    digitalWrite(relayIN1, HIGH);
    digitalWrite(relayIN2, LOW);
  }

  delay(200); 
}