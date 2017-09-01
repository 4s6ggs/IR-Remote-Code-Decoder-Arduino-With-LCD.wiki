Welcome to the IR-Remote-Code-Decoder-Arduino-With-LCD wiki!
#include "IRremote.h"                                                               
#include "LiquidCrystal.h"                                                        

LiquidCrystal lcd(6,7, 8, 9, 10, 11);                                        
int IRpin = A0;                                                                  
IRrecv irrecv(IRpin);                                                             
decode_results RIR;                                                          

void setup () {
  irrecv.enableIRIn();                                                            
  lcd.begin(16, 2);                                                                 
 
  lcd.setCursor(3, 0);                                                         
  lcd.print("IR Remote");                                                           
  lcd.setCursor(5, 1);
  lcd.print("Sensor");
  delay(2000);                                                                  
  lcd.clear();                                                                                                                          
                                                
  lcd.setCursor(1, 0);                                                     
  lcd.print("Gayan Sameera");                                              
  lcd.setCursor(5, 1);                                          
  lcd.print("4S6GGS");                                   
  delay(3500);                                                    
  lcd.clear();                                                                
}

void loop () {    
  if (irrecv.decode(&RIR)) {                                                   
                                           
      irrecv.resume();  