# TEXT-TO-MORSE-CODE-CONVERTER-USING-ESP32

# components-used 
* **ESP32 WROOM:** The main microcontroller board processing the input data, converting it to morse code and controlling the output.
* **LED LIGHT:** The output medium via which the morse code is displayed.
* **Arduino ide:** The medium to write code for esp32 and to upload it.
* **Resistor:** 220 ohm resistor is used to limit the current going to the led.
* **Bread Board:** The standard bread board to form a closed loop connection of the circuit.
# Principle of Working
The ESP32 WROOM module is used in Access point configuration to obtain the text input that has to be converted to morse code via the self hosted server of ESP32.Thus the input is received via the self hosted website and it is converted to morse code via lookup table. Once converted the morse code is displayed by blinking.
## Morse Code Reference

| Character | Morse | Character | Morse |
|:---------:|:-----:|:---------:|:-----:|
| A | `.-`   | N | `-.`   |
| B | `-...` | O | `---`  |
| C | `-.-.` | P | `.--.` |
| D | `-..`  | Q | `--.-` |
| E | `.`    | R | `.-.`  |
| F | `..-.` | S | `...`  |
| G | `--.`  | T | `-`    |
| H | `....` | U | `..-`  |
| I | `..`   | V | `...-` |
| J | `.---` | W | `.--`  |
| K | `-.-`  | X | `-..-` |
| L | `.-..` | Y | `-.--` |
| M | `--`   | Z | `--..` |

| Digit | Morse | Digit | Morse |
|:-----:|:-----:|:-----:|:-----:|
| 0 | `-----` | 5 | `.....` |
| 1 | `.----` | 6 | `-....` |
| 2 | `..---` | 7 | `--...` |
| 3 | `...--` | 8 | `---..` |
| 4 | `....-` | 9 | `----.` |

## Timing Rules

| Element | Duration |
|---------|----------|
| Dot (on)| 1 unit |
| Dash (on)| 3 units |
| Gap between symbols (off)| 1 unit |
| Gap between letters (off)| 3 units |
| Gap between words (off)| 7 units |

# User Interface
<img width="1080" height="610" alt="Screenshot 2026-09-30 125012" src="https://github.com/GamerVSPS/TEXT-TO-MORSE-CODE-CONVERTER-USING-ESP32/blob/main/3.jpeg" alt="Alt text describing the image" width="500">
<img width="1080" height="437" alt="Screenshot 2026-09-30 125012" src="https://github.com/GamerVSPS/TEXT-TO-MORSE-CODE-CONVERTER-USING-ESP32/blob/main/2.jpeg" alt="Alt text describing the image" width="500">

# Serial Monitor 
<img width="577" height="756" alt="Screenshot 2026-09-30 125012" src="https://github.com/GamerVSPS/TEXT-TO-MORSE-CODE-CONVERTER-USING-ESP32/blob/main/5.png" alt="Alt text describing the image" width="500">


# Physical Circuit
<img width="1258" height="1600" alt="Screenshot 2026-09-30 125012" src="https://github.com/GamerVSPS/TEXT-TO-MORSE-CODE-CONVERTER-USING-ESP32/blob/main/4.jpeg" alt="Alt text describing the image" width="500">
