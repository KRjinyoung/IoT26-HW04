# Raspberry Pi GPIO Web Control
A lightweight Python web application powered by Flask that allows users to control Raspberry Pi GPIO pins through a web interface. This project features a responsive UI built with Bootstrap, making it accessible from both desktop and mobile browsers.

## 🚀 Features
Real-time Control: Toggle GPIO pins ON and OFF with a single click.

State Monitoring: The interface automatically reflects the current state of the pins.

Responsive Design: Uses Bootstrap 3 for a clean, mobile-friendly layout.

Dynamic Templates: Utilizes Jinja2 templates to render pin data dynamically.

## 🛠️ Hardware Requirements
Raspberry Pi (Any model with GPIO headers)

MicroSD Card with Raspberry Pi OS installed

LEDs, Relays, or other components connected to GPIO pins

## 💻 Software Setup
1. Prerequisites
Ensure your system is up to date and you have Python installed:

Bash
sudo apt-get update
sudo apt-get install python3-pip
2. Install Dependencies
Install the Flask framework:

Bash
pip3 install flask
(Note: RPi.GPIO is usually pre-installed on Raspberry Pi OS. If not, use pip3 install RPi.GPIO.)

3. File Structure
Organize your project directory as follows:

Plaintext
.
├── app.py             # The Python Flask application
└── templates/
    └── main.html      # The HTML interface
## 🔌 GPIO Configuration
By default, this project is configured to control the following pins:

GPIO 23

GPIO 24

To add more pins, simply update the pins dictionary in app.py:

Python
pins = {
    23: {'name': 'GPIO 23', 'state': GPIO.LOW},
    24: {'name': 'GPIO 24', 'state': GPIO.LOW},
    # Add more pins here
}
## 🏃 Usage
Navigate to the project folder.

Run the application with administrative privileges (required for GPIO access):

Bash
sudo python3 app.py
Open your web browser and enter your Raspberry Pi's IP address:

Plaintext
http://<your_pi_ip_address>:80
⚠️ Safety Note
When connecting components to the GPIO pins, ensure you use appropriate resistors to prevent damaging your Raspberry Pi. Always double-check your wiring before powering on the device.

📜 License
This project is open-source and available for modification and distribution.