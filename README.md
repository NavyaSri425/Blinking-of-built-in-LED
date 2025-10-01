# Arduino Built-in LED Blinking Project (using Arduino IDE, Picsimlab softwares)
## This project demonstrates how to blink the **built-in LED** on an Arduino UNO using software.  

## 🛠️ Components Required
 - Arduino UNO (or any board with built-in LED on pin 13)
- Arduino IDE installed
- Picsimlab installed

✅ No external components are needed!

## 💻 Arduino Code

```cpp
// Blink the built-in LED on Arduino UNO
void setup()
{
  pinMode(ledPin, OUTPUT); 
}

void loop()
{
  digitalWrite(13, HIGH); // Turn ON LED
  delay(1000);                // Wait 1 second
  digitalWrite(13, LOW);  // Turn OFF LED
  delay(1000);                // Wait 1 second
}
```
## 🎯 How It Works

- Arduino configures the built-in LED pin (13) as an output.
- The LED alternates between ON and OFF.
- Each state lasts for 1 second using delay(1000) i.e.,1000ms= 1sec

## 🚀 Future Enhancements

- Change blink speed.
- Use millis() for non-blocking blinking.
- Try different patterns on multiple LEDs.

## 📚 Learning Outcome
- Basics of Arduino programming.
- Understanding pinMode(), digitalWrite(), and delay().
- Running first Arduino sketch.
