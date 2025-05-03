![WhatsApp Image 2025-05-03 at 09 03 54_b5386e8b](https://github.com/user-attachments/assets/16a33b27-352e-47ad-bbd9-8bceb083333e)
#include "Arduino.h"
#include "LiquidCrystal.h"
#include "PIR.h"
#include "Servo.h"



#define LCD_PIN_RS	7
#define LCD_PIN_E	6
#define LCD_PIN_DB4	2
#define LCD_PIN_DB5	3
#define LCD_PIN_DB6	4
#define LCD_PIN_DB7	5
#define PIR_PIN_SIG	8
#define SERVO360MICRO_PIN_SIG	9




LiquidCrystal lcd(LCD_PIN_RS,LCD_PIN_E,LCD_PIN_DB4,LCD_PIN_DB5,LCD_PIN_DB6,LCD_PIN_DB7);
PIR pir(PIR_PIN_SIG);
Servo servo360Micro;



const int timeout = 10000;       //define timeout of 10 sec
char menuOption = 0;
long time0;


void setup() 
{

    Serial.begin(9600);
    while (!Serial) ; // wait for serial port to connect. Needed for native USB
    Serial.println("start");
    
  
    lcd.begin(16, 2);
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
    
    bool pirVal = pir.read();
    Serial.print(F("Val: ")); Serial.println(pirVal);

    }
    else if(menuOption == '3') {
    
    delay(2000);                              
    servo360Micro.write(0);   
    delay(2000);                              
    servo360Micro.write(90);    
    delay(2000);                              
    servo360Micro.detach();                   
    }
    
    if (millis() - time0 > timeout)
    {
        menuOption = menu();
    }
    
}




char menu()
{

    Serial.println(F("\nWhich component would you like to test?"));
    Serial.println(F("(1) LCD 16x2"));
    Serial.println(F("(2) Infrared PIR Motion Sensor Module"));
    Serial.println(F("(3) Continuous Rotation Micro Servo - FS90R"));
    Serial.println(F("(menu) send anything else or press on board reset button\n"));
    while (!Serial.available());

    
    while (Serial.available()) 
    {
        char c = Serial.read();
        if (isAlphaNumeric(c)) 
        {   
            
            if(c == '1') 
    			Serial.println(F("Now Testing LCD 16x2"));
    		else if(c == '2') 
    			Serial.println(F("Now Testing Infrared PIR Motion Sensor Module"));
    		else if(c == '3') 
    			Serial.println(F("Now Testing Continuous Rotation Micro Servo - FS90R"));
            else
            {
                Serial.println(F("illegal input!"));
                return 0;
            }
            time0 = millis();
            return c;
        }
    }
}