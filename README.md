#include<wifi.h>

const char* ssid="esp32_hotspot";
const char* pass="1245678";

void setup() {
serial.begin(115200);
wifi.softAP(ssid,pass);
serial.printin("hotspot started");
}

void loop() {
  // put your main code here,to run repeatedly ;
  }
