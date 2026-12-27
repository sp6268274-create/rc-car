# rc-car
rc car made on tinkercad
#include <Servo.h>
#include <IRremote.h>

// ---- Pin Map (match to your Brilliant Snicket wires) ----
const int SERVO_PIN = 8;      // Micro servo signal
const int IR_PIN    = 2;      // IR sensor OUT (yellow wire)
const int TRIG_PIN  = 12;     // HC-SR04 TRIG
const int ECHO_PIN  = 13;     // HC-SR04 ECHO

// L293D Motor A (Left)
const int ENA = 9;            // PWM
const int IN1 = 7;            // Moved off D2 so IR can use D2
const int IN2 = 3;

// L293D Motor B (Right)
const int ENB = 10;           // PWM
const int IN3 = 4;
const int IN4 = 5;

const int DRIVE_SPEED  = 180; // ~70% PWM (0-255)
const int STOP_DIST_CM = 20;

Servo scanServo;
IRrecv irrecv(IR_PIN);
decode_results results;

bool autoMode = false;

void setMotors(int leftDir, int rightDir, int speedVal = DRIVE_SPEED) {
  if (leftDir > 0) {
    digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW);
  } else if (leftDir < 0) {
    digitalWrite(IN1, LOW);  digitalWrite(IN2, HIGH);
  } else {
    digitalWrite(IN1, LOW);  digitalWrite(IN2, LOW);
  }

  if (rightDir > 0) {
    digitalWrite(IN3, HIGH); digitalWrite(IN4, LOW);
  } else if (rightDir < 0) {
    digitalWrite(IN3, LOW);  digitalWrite(IN4, HIGH);
  } else {
    digitalWrite(IN3, LOW);  digitalWrite(IN4, LOW);
  }

  analogWrite(ENA, leftDir == 0 ? 0 : speedVal);
  analogWrite(ENB, rightDir == 0 ? 0 : speedVal);
}

long readDistanceCm() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  long duration = pulseIn(ECHO_PIN, HIGH, 25000);
  if (duration == 0) return 999;
  return (duration * 34) / 2000;
}

void runObstacleAvoidance() {
  long frontCm = readDistanceCm();
  if (frontCm > STOP_DIST_CM) {
    setMotors(1, 1);
    return;
  }

  setMotors(0, 0);
  delay(150);

  scanServo.write(150); // Look left
  delay(350);
  long leftCm = readDistanceCm();

  scanServo.write(30);  // Look right
  delay(350);
  long rightCm = readDistanceCm();

  scanServo.write(90);  // Center
  delay(250);

  setMotors(-1, -1, 150);
  delay(250);

  if (leftCm >= rightCm) {
    setMotors(-1, 1, 170); // Pivot left
  } else {
    setMotors(1, -1, 170); // Pivot right
  }
  delay(400);
  setMotors(0, 0);
}

void handleCommand(char cmd) {
  switch (cmd) {
    case 'F': case 'f': case 'W': case 'w':
      autoMode = false;
      setMotors(1, 1);
      break;
    case 'B': case 'b': case 'S': case 's':
      autoMode = false;
      setMotors(-1, -1);
      break;
    case 'L': case 'l': case 'A': case 'a':
      autoMode = false;
      setMotors(-1, 1);
      break;
    case 'R': case 'r': case 'D': case 'd':
      autoMode = false;
      setMotors(1, -1);
      break;
    case 'X': case 'x':
      autoMode = false;
      setMotors(0, 0);
      break;
    case 'M': case 'm':
      autoMode = !autoMode;
      if (!autoMode) setMotors(0, 0);
      break;
  }
}

void setup() {
  Serial.begin(9600);

  pinMode(ENA, OUTPUT); pinMode(IN1, OUTPUT); pinMode(IN2, OUTPUT);
  pinMode(ENB, OUTPUT); pinMode(IN3, OUTPUT); pinMode(IN4, OUTPUT);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  scanServo.attach(SERVO_PIN);
  scanServo.write(90);

  irrecv.enableIRIn();
  setMotors(0, 0);
}

void loop() {
  if (Serial.available() > 0) {
    handleCommand(Serial.read());
  }

  if (irrecv.decode(&results)) {
    Serial.print("IR: 0x");
    Serial.println(results.value, HEX);
    // Map your remote's printed HEX codes here:
    // case 0xFD807F: handleCommand('F'); break;
    irrecv.resume();
  }

  if (autoMode) {
    runObstacleAvoidance();
  }
}
