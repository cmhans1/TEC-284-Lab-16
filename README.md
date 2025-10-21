# TEC-284-Lab-16
LED control with a web server
//downloading bottle
from bottle import route, run, template
@route ('/hello/<name>')
def index (name):
    return template('<b>Hello {{name}}</b>!', name = name)
run (host='10.1.0.66', port=8080, debug=True)

//lab 16 clone with my ip address
from bottle import route, run
from gpiozero import LED, Button

leds = [LED(18), LED(23), LED(24)]
switch = Button(25)

def switch_status():
    if switch.is_pressed:
        return 'Down'
    else:
        return 'Up'

def html_for_led(led_number):
    i = str(led_number)
    result = " <input type='button' onClick='changed(" + i + ")' value='LED " + i + "'/>"
    return result

@route('/')
@route('/<led_number>')
def index(led_number="n"):
    if led_number == 'favicon.ico':
        return  # Skip execution for favicon requests
   
    if led_number != "n":
        leds[int(led_number)].toggle()
    response = "<script>"
    response += "function changed(led)"
    response += "{"
    response += "  window.location.href='/' + led"
    response += "}"
    response += "</script>"
    
    response += '<h1>GPIO Control</h1>'
    response += '<h2>Button=' + switch_status() + '</h2>'
    response += '<h2>LEDs</h2>'
    response += html_for_led(0) 
    response += html_for_led(1) 
    response += html_for_led(2) 
    return response

run(host='10.1.0.66', port=80)

//lab 16 script with my ip address
from flask import Flask, render_template
from gpiozero import LED
app = Flask(__name__)
led = LED(18) # Change to match your LED!
@app.route(‘/’)
def index():
return render_template(‘HTML Code.html’)
@app.route(‘/toggle/<action>‘)
def LEDControl(action):
if action == ‘on’:
led.on()
return ‘LED Turned On’
elif action == ‘off’:
led.off()
return ‘LED Turned Off’
else:
return ‘Invalid Action’
if __name__ == ‘__main__’:
app.run(host=‘10.1.0.66’, port=80)
