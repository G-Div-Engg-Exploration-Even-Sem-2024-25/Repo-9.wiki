![WhatsApp Image 2025-05-03 at 10 53 41_fa284d6b](https://github.com/user-attachments/assets/4a5691d4-b0d9-40be-8e77-067ad84cd88f)




// Pin Definitions
const int irSensorPin = 3;   // IR Sensor OUT pin
const int relayIN1 = 8;      // Relay Channel 1
const int relayIN2 = 9;      // Relay Channel 2

void setup() {
  // Initialize serial monitor (optional, for debugging)
  Serial.begin(9600);

  // Pin modes
  pinMode(irSensorPin, INPUT);
  pinMode(relayIN1, OUTPUT);
  pinMode(relayIN2, OUTPUT);

  // Make sure motor is OFF initially (HIGH = OFF for active LOW relay)
  digitalWrite(relayIN1, HIGH);
  digitalWrite(relayIN2, HIGH);
}

void loop() {
  // Read IR sensor
  int irValue = digitalRead(irSensorPin);
  Serial.print("IR Sensor Value: ");
  Serial.println(irValue);

  // Active LOW IR sensor: LOW = object detected
  if (irValue == HIGH) {
    // Object detected → turn ON motor via relay (LOW = ON for active LOW relay)
    digitalWrite(relayIN1, LOW);
    digitalWrite(relayIN2, LOW);
  } else {
    // No object → turn OFF motor
    digitalWrite(relayIN1, HIGH);
    digitalWrite(relayIN2, LOW);
  }

  delay(100); // Small delay for stability
}