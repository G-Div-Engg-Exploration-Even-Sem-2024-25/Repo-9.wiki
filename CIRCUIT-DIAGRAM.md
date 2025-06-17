![WhatsApp Image 2025-05-03 at 10 53 41_fa284d6b](https://github.com/user-attachments/assets/4a5691d4-b0d9-40be-8e77-067ad84cd88f)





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