# Line-Follower

#include <SoftwareSerial.h>

SoftwareSerial bluetooth(10, 11); // RX, TX pins for Bluetooth communication
int leftSensor = 2;
int centerSensor = 3;
int rightSensor = 4;
int direction = 0; // 0 = forward, 1 = left, 2 = right
unsigned long startTime = 0;

void setup() {
  pinMode(leftSensor, INPUT);
  pinMode(centerSensor, INPUT);
  pinMode(rightSensor, INPUT);

  bluetooth.begin(9600);
}

void loop() {
  if (bluetooth.available()) {
    char command = bluetooth.read();
    if (command == 'F') {
      direction = 0;
    }
    else if (command == 'L') {
      direction = 1;
    }
    else if (command == 'R') {
      direction = 2;
    }
    else if (command == 'S') {
      direction = -1;
    }
  }

  int leftValue = digitalRead(leftSensor);
  int centerValue = digitalRead(centerSensor);
  int rightValue = digitalRead(rightSensor);

  // Move in the specified direction
  if (direction == 0) {
    if (leftValue == LOW && centerValue == LOW && rightValue == LOW) {
      forward();
    }
    else if (leftValue == LOW) {
      turnLeft();
    }
    else if (rightValue == LOW) {
      turnRight();
    }
    else if (centerValue == LOW && rightValue == LOW) {
      forward();
      slightLeft();
    }
    else if (centerValue == LOW && leftValue == LOW) {
      forward();
      slightRight();
    }
    else {
      stop();
    }
  }
  else if (direction == 1) {
    if (leftValue == LOW) {
      forward();
    }
    else if (centerValue == LOW && rightValue == LOW) {
      turnLeft();
    }
    else if (rightValue == LOW) {
      slightLeft();
    }
    else {
      stop();
    }
  }
  else if (direction == 2) {
    if (rightValue == LOW) {
      forward();
    }
    else if (centerValue == LOW && leftValue == LOW) {
      turnRight();
    }
    else if (leftValue == LOW) {
      slightRight();
    }
    else {
      stop();
    }
  }
  else {
    stop();
  }

  // If 5 seconds have passed, return to initial position
  if (millis() - startTime >= 5000) {
    while (true) {
      int leftValue = digitalRead(leftSensor);
      int centerValue = digitalRead(centerSensor);
      int rightValue = digitalRead(rightSensor);

      if (centerValue == LOW) {
        forward();
      }
      else if (leftValue == LOW) {
        turnRight();
      }
      else if (rightValue == LOW) {
        turnLeft();
      }
      else {
        stop();
        break;
      }
    }

    direction = 0;
    startTime = millis();
  }
}

void forward() {
  // code for moving forward
}

void turnLeft() {
  // code for turning left
}

void turnRight() {
  // code for turning right
}

void slightLeft() {
  // code for moving slightly to the left
}

void slightRight() {
  // code for moving slightly to the right
}

void stop() {
  // code for stopping
}
