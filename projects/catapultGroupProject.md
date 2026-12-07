# Model Car: Mechanical Design & Control Software
**Role:** Programmer, Designer | **Tools:** C++, Inventor, AutoCAD, Git | [View Source Code on GitHub]([https://github.com](https://github.com/JasonS544/GENG1201_Smart_Car_Project))

## Overview & Requirements
* **Objective:** Design and program a scale model vehicle capable of Follow a line, complete obstacle avoidance, then shoot ping pong balls into a catapult
* **Key Constraints:** Had to be 3 m away from target.

## Control Software & Electronics
The code snippet below is the obstacle avoidance for the car

```cpp
void avoidObstacle() {
    Serial.println("Obstacle detected! Avoiding...");

    // 1. Stop immediately
    move(stop_it, 0);
    delay(200);

    // 2. Scan right (servo @ 0) and left (servo @ 180) for clearance
    servoControl(0);
    delay(300);
    readUltrasonicSensor(get_Distance);
    int distRight = get_Distance;
    Serial.print("Right clearance: "); Serial.println(distRight);

    servoControl(180);
    delay(300);
    readUltrasonicSensor(get_Distance);
    int distLeft = get_Distance;
    Serial.print("Left clearance: "); Serial.println(distLeft);

    // Return servo to forward position
    servoControl(90);
    delay(200);

    // 3. Reverse to create space
    move(Backward, 60);
    delay(600);
    move(stop_it, 0);
    delay(200);

    // 4. Turn toward the side with more clearance
    if (distRight >= distLeft) {
        Serial.println("Turning Right to avoid");
        move(Right, 60);
    }
    else {
        Serial.println("Turning Left to avoid");
        move(Left, 60);
    }
    delay(600);
    move(stop_it, 0);
    delay(200);
}
```

## Testing, Results & Iterations
* **Metric 1:** Achieved Line Following, Car made it to final position
* **Lesson Learned:** Better Catapult Design, our system was a little difficult to understand

[← Back to Portfolio Home](../index.html)
