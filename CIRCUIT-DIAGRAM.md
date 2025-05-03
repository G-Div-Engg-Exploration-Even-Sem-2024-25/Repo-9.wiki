![WhatsApp Image 2025-05-03 at 10 53 41_fa284d6b](https://github.com/user-attachments/assets/4a5691d4-b0d9-40be-8e77-067ad84cd88f)
#include "Arduino.h"
#include "LiquidCrystal.h"
#include "IRremote.h"
#include "Servo.h"


// Pin Definitions
#define LCD_PIN_RS	8
#define LCD_PIN_E	7
#define LCD_PIN_DB4	2
#define LCD_PIN_DB5	4
#define LCD_PIN_DB6	5
#define LCD_PIN_DB7	6
#define SERVO9G_PIN_SIG	9




const int servo9gRestPosition   = 20;  //Starting position
const int servo9gTargetPosition = 150; //Position when event is detected

LiquidCrystal lcd(LCD_PIN_RS,LCD_PIN_E,LCD_PIN_DB4,LCD_PIN_DB5,LCD_PIN_DB6,LCD_PIN_DB7);
IRsend ir_led;
Servo servo9g;



const int timeout = 10000;       //define timeout of 10 sec
char menuOption = 0;
long time0;


void setup() 
{
    
    Serial.begin(9600);
    while (!Serial) ; // wait for serial port to connect. Needed for native USB
    Serial.println("start");
    
    
lcd.begin(16, 2);
    servo9g.attach(SERVO9G_PIN_SIG);
    servo9g.write(servo9gRestPosition);
    delay(100);
    servo9g.detach();
    menuOption = menu();
    
}


void loop() 
{
    
    
    if(menuOption == '1') {
    
    lcd.setCursor(0, 0);
    lcd.print("Circuito Rocks !");
    
    lcd.noDisplay();
    delay(500);
    
    lcd.display();
    delay(500);
    }
    else if(menuOption == '2') {
    
lcd.noDisplay();
    delay(500);
   
    lcd.display();
    delay(500);
    }
    else if(menuOption == '2') {
    
    ir_led.sendSony(0xa90, 12);          
    delay(1000);                              

    }
    else if(menuOption == '3') {
        servo9g.write(servo9gTargetPosition);      delay(500);                              
    delay(500);                              
    servo9g.detach();                    
    }
    
    if (millis() - time0 > timeout)
    {
        menuOption = menu();
    }
    
}