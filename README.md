# Circuit-Playground-Basics


## Helpful Links

Online IDE - [https://code.circuitpython.org/](https://code.circuitpython.org/)

API Reference - [https://docs.circuitpython.org/projects/circuitplayground/en/latest/api.html](https://docs.circuitpython.org/projects/circuitplayground/en/latest/api.html)

Install Circuit Python - [https://circuitpython.org/board/circuitplayground_express/](https://circuitpython.org/board/circuitplayground_express/)

## Starter Code

```python
from adafruit_circuitplayground import cp
from time import sleep

while True:
    print("You are connected! Program running...")
```

## Red LED

```python
cp.red_led = True  # Turns the LED on
```

```python
cp.red_led = False  # Turns the LED off
```

![Red LED](https://docs.circuitpython.org/projects/circuitplayground/en/latest/_images/red_led.jpg)

## Buttons

```python
cp.button_a  # Will either be True or False
```

![A Button](https://docs.circuitpython.org/projects/circuitplayground/en/latest/_images/button_a.jpg)

```python
cp.button_b  # Will either be True or False
```

![B Button](https://docs.circuitpython.org/projects/circuitplayground/en/latest/_images/button_b.jpg)



## Switch

```python
cp.switch  # Will either be True or False
```

![Switch](https://docs.circuitpython.org/projects/circuitplayground/en/latest/_images/slide_switch.jpg)


