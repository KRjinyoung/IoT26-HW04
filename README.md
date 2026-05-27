# 🌐 Raspberry Pi Flask GPIO Web Server

This project implements a simple web-based GPIO control system using a Raspberry Pi and Flask.  
Through a web browser, users can turn GPIO-connected devices such as LEDs on and off in real time.

---

## 🛠️ Development Environment

- **Hardware**: Raspberry Pi
- **OS**: Raspberry Pi OS
- **Language**: Python
- **Framework**: Flask
- **GPIO Library**: RPi.GPIO
- **Frontend**: HTML, Bootstrap 3

---

## 📌 Project Overview

The system provides a lightweight web interface for controlling Raspberry Pi GPIO pins.

When the user accesses the web page, the current state of each GPIO pin is displayed.  
Depending on the pin state, the page shows either a **Turn on** or **Turn off** button.

The backend Flask server receives the button request and changes the GPIO output state accordingly.

---

## 📁 Project Structure

```text
project/
├── app.py
└── templates/
    └── main.html
```

---

## 🔌 GPIO Pin Setup

Two GPIO pins are used as output pins.

| GPIO Pin | Name | Mode | Initial State |
|---------|------|------|---------------|
| GPIO 23 | GPIO 23 | Output | LOW |
| GPIO 24 | GPIO 24 | Output | LOW |

> **Note:** If LEDs are connected to the GPIO pins, use a proper resistor such as 220Ω in series to protect the LEDs.

---

## 🧩 Frontend Template

The web page is rendered using Flask’s Jinja2 template engine.  
It loops through the GPIO pin dictionary and displays the current state of each pin.

```html
{% for pin in pins %}
    <h2>{{ pins[pin].name }}
    {% if pins[pin].state == true %}
        is currently <strong>on</strong></h2>
        <a href="/{{ pin }}/off" class="btn btn-block btn-lg btn-default" role="button">Turn off</a>
    {% else %}
        is currently <strong>off</strong></h2>
        <a href="/{{ pin }}/on" class="btn btn-block btn-lg btn-primary" role="button">Turn on</a>
    {% endif %}
{% endfor %}
```

---

## ⚙️ Backend Code

The Flask application controls the GPIO pins using the `RPi.GPIO` library.

```python
import RPi.GPIO as GPIO
from flask import Flask, render_template

app = Flask(__name__)

GPIO.setmode(GPIO.BCM)

pins = {
    23: {'name': 'GPIO 23', 'state': GPIO.LOW},
    24: {'name': 'GPIO 24', 'state': GPIO.LOW}
}

for pin in pins:
    GPIO.setup(pin, GPIO.OUT)
    GPIO.output(pin, GPIO.LOW)


@app.route("/")
def main():
    for pin in pins:
        pins[pin]['state'] = GPIO.input(pin)

    templateData = {'pins': pins}
    return render_template('main.html', **templateData)


@app.route("/<changePin>/<action>")
def action(changePin, action):
    changePin = int(changePin)
    deviceName = pins[changePin]['name']

    if action == "on":
        GPIO.output(changePin, GPIO.HIGH)
        message = "Turned " + deviceName + " on."

    if action == "off":
        GPIO.output(changePin, GPIO.LOW)
        message = "Turned " + deviceName + " off."

    for pin in pins:
        pins[pin]['state'] = GPIO.input(pin)

    templateData = {'pins': pins}
    return render_template('main.html', **templateData)


if __name__ == "__main__":
    try:
        app.run(host='0.0.0.0', port=80, debug=False)
    finally:
        GPIO.cleanup()
```

---

## 🚀 How to Run

### 1. Install Required Packages

```bash
sudo apt update
sudo apt install python3-flask python3-rpi.gpio -y
```

Or install Flask with pip:

```bash
pip install flask
```

---

### 2. Create the Project Files

Create the following structure:

```text
project/
├── app.py
└── templates/
    └── main.html
```

Place the Python code in `app.py` and the HTML template in `templates/main.html`.

---

### 3. Run the Flask Server

Because the server uses port 80, run it with administrator privileges.

```bash
sudo python3 app.py
```

---

### 4. Access the Web Page

Open a web browser and enter the Raspberry Pi IP address.

```text
http://<Raspberry-Pi-IP>
```

Example:

```text
http://192.168.0.10
```

---

## ✅ Result

The web page displays the current state of each GPIO pin.  
Users can click the button to turn each GPIO-connected device on or off.

- If the GPIO pin is currently **LOW**, the page shows a **Turn on** button.
- If the GPIO pin is currently **HIGH**, the page shows a **Turn off** button.

This project demonstrates how a Raspberry Pi can be used as a simple IoT web server for controlling hardware devices through a browser.

---

## ⚠️ Notes

- The app uses **BCM pin numbering**, not physical pin numbering.
- Make sure the selected GPIO pins are connected correctly.
- Use resistors when connecting LEDs.
- Running on port 80 requires `sudo`.
- Always call `GPIO.cleanup()` when the program exits to safely release GPIO resources.