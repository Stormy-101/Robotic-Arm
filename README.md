# Robotic-Arm

# Robotic Arm Project

## Project Gallery

### 1. Robotic Arm Components and Functions
![Robotic Arm Components](./Robotic%20Arm%20with%20Parts%20and%20Functions.jpg)

### 2. Industrial Robotic Arm
![Industrial Robotic Arm](./Industrial%20Robotic%20Arm%20stock%20photography.jpg)

### 3. Industrial Robot Arm
![Industrial Robot Arm](./Industrial%20Robot%20Arm%20royalty%20free%20stock%20images.jpg)


How it works

All six servos ramp toward their targets at a capped speed (75°/s by default). This avoids current spikes and sudden swings.
The shoulder gets a small feedback trim on top of that ramp. Once the commanded angle is reached, it compares the pot's angle with the target and nudges by 0.15° per tick, ignoring errors under 1.5°. The trim is capped at ±12°, so a disconnected or noisy pot can't send the arm somewhere crazy.
Soft limits are enforced when a slider command arrives, so a bad command can't drive a joint past its range.
The web page has six sliders, Save pose, Recall pose and Home. Poses are stored in your browser, not on the ESP32. The page also shows the shoulder's measured angle live.
At power-up, servos are enabled one at a time with a short delay so the supply isn't hit all at once.

Before first run

Enter your WiFi details at the top of the file.
Calibrate the pot. Leave the arm unpowered, move the shoulder to two known angles (say 45° and 135°) and note the pot raw= value the sketch prints over Serial at each. Put those into CAL_ANGLE_A/B and CAL_ADC_A/B. The pot can read in either direction, since the two-point math handles the sign.
Set MIN_A and MAX_A for each joint to match your printed arm, and tighten them until you've confirmed nothing collides.
Adjust PULSE_MIN_US and PULSE_MAX_US per servo if one buzzes or strains at its extremes.

First test
Run it with the arm's links removed or with the servos unloaded, and watch the serial log. Check that moving the shoulder slider makes angle= follow target=. If the trim drifts to ±12° and sticks there, the pot direction or calibration is wrong.

If you tell me which servo models and pot you ended up with, I can tune the pulse ranges and gains. I can also add a saved-poses feature stored on the ESP32 itself, or a smooth multi-pose playback sequence.


VACUUM CLEANER CAPABILITY

I would like the robot to have vacuum cleaner capabilities such that as it moves it can suck dust particles and sand particles from pavements.
The initial design features two suckers that deposits its contents in a different compartment different from that of large plastic materials and trash. 

The vacuum module will have five main components:
1. Suction nozzle – collects waste from the ground.
2. Suction chamber – directs incoming air and waste.
3. DC blower fan – creates suction.
4. Dust filter – prevents debris from reaching the fan.
5. Waste container – stores collected waste.
