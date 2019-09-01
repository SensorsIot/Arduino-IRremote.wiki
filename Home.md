For the ESP32, this doesn't seem to shut the carrier off after transmission. I added 
ledcDetachPin(timerPwmPin);
pinMode(timerPwmPin, INPUT);
as the last lines in the IRsend function in ir_XXX.cpp files as a fix for me.

Thanks for making this for the ESP32!