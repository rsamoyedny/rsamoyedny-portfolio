# Project Soundie: *Frog Choir*

For this project [Rafa](), [Mint](), and I worked a singing choir of frogs! When close enough to the frogs, a modified version of [Ghost Choir]() starts playing and the frog's mouths start moving. The closer you get to the choir, the faster they sing!

This works by reading the distance through an ultrasonic distance sensor. When within 100cm of the sensor, three piezos will loop through a pre-programmed list of notes while three servos will set their angles based on the notes played.

My main contribution to the project was getting three piezos to play [Ghost Choir](), and there were plenty of difficulties getting it to work. Due to how programming piezos on Arduino works, each piezo requires it's own timer to play. The standard Tone library only allows the use of one timer, and therefore only one piezo can play at a time.

I eventualy found another [Tone]() library that allowed the use of multiple Arduino timers. But there was another issue, our R4 WiFi's only have three timers. All timers would have to be used up meaning no timer could be used for any delay() or pulseIn() function calls. I tried solving this issue using serial communication between Adruinos before I remembered that I had an Arduino Mega 2560. An Arduino with six timers!



[WIP]

## Video
[WIP]

## Code for Arduino Mega 2560
``` arduino
#include "Tone.h"
#include <SoftServo.h>

#define DIST_PIN_TRIG 5
#define DIST_PIN_ECHO 6
#define BUZZER_PIN_0 8
#define BUZZER_PIN_1 12
#define BUZZER_PIN_2 10

#define NO_NOTE -1

SoftServo servo_a;
SoftServo servo_b;
SoftServo servo_c;

// distance variables
float duration, distance;

// tone/song varables
const int BUZZER_COUNT = 3;
int BUZZER_PINS[] = { BUZZER_PIN_0, BUZZER_PIN_1, BUZZER_PIN_2 };
Tone BUZZER_TONES[] = { Tone(), Tone(), Tone() };

const int SONG_NOTES[][BUZZER_COUNT] = {
  // m1
  { NOTE_FS4, NO_NOTE, NO_NOTE },
  { NO_NOTE, NO_NOTE, NO_NOTE },
  { NOTE_A4, NO_NOTE, NO_NOTE },
  { NOTE_GS4, NO_NOTE, NO_NOTE },

  // m2
  { NOTE_G4, NO_NOTE, NO_NOTE },
  { NOTE_B4, NOTE_G4, NO_NOTE },
  { NOTE_B4, NOTE_F4, NO_NOTE },

  // m3
  { NOTE_A4, NOTE_F4, NO_NOTE },
  { NO_NOTE, NO_NOTE, NO_NOTE },
  { NOTE_CS5, NOTE_A4, NOTE_FS4 },
  { NOTE_C5, NOTE_GS4, NOTE_F4 },

  // m4
  { NOTE_B4, NOTE_G4, NOTE_E4 },
  { NOTE_D5, NOTE_B4, NOTE_E4 },
  { NOTE_B4, NOTE_G4, NOTE_E4 },
  { NOTE_G4, NOTE_D4, NOTE_E4 },
  { NOTE_FS4, NOTE_CS4, NOTE_A3 },
  { NOTE_E4, NOTE_CS4, NOTE_E3 },

  // m5
  { NOTE_FS4, NOTE_AS4, NOTE_D4 },
  { NO_NOTE, NO_NOTE, NO_NOTE },
  { NOTE_A4, NOTE_CS5, NOTE_FS4 },
  { NOTE_GS4, NOTE_C5, NOTE_F4 },

  // m6
  { NOTE_G4, NOTE_B4, NOTE_E4 },
  { NOTE_G4, NOTE_B4, NO_NOTE },
  { NOTE_B4, NOTE_G4, NOTE_E4 },
  { NOTE_B4, NOTE_F4, NOTE_CS4 },

  // m7
  { NOTE_A4, NOTE_FS4, NOTE_D4 },
  { NO_NOTE, NO_NOTE, NO_NOTE },
  { NOTE_CS5, NOTE_A4, NOTE_FS4 },
  { NOTE_C5, NOTE_GS4, NOTE_F4 },

  // m8
  { NOTE_B4, NOTE_G4, NOTE_E4 },
  { NOTE_D5, NOTE_B4, NOTE_E4 },
  { NOTE_B4, NOTE_G4, NOTE_E4 },
  { NOTE_G4, NOTE_D4, NOTE_E4 },
  { NOTE_FS4, NOTE_CS4, NOTE_A3 },
  { NOTE_E4, NOTE_CS4, NOTE_A3 }
};
float SONG_NOTE_DURATIONS[] = {
  1, 1, 1, 1,
  2, 1, 1,
  1, 1, 1, 1,
  1, .33f, .33f, .33f, 1, 1,
  1, 1, 1, 1,
  2, 0, 1, 1,
  1, 1, 1, 1,
  1, .33f, .33f, .33f, 1, 1
};  // in beats
int SONG_POSITION_COUNT = sizeof(SONG_NOTE_DURATIONS) / sizeof(float);
int songPosition = 0;
float songTimeStep = 0;  // in seconds

float stopSongTimeStep = 0;
float SONG_STOP_CTDWN = .5f; // time before song stops playing
float SONG_RESET_CTDWN = 2.0f; // time before song is reset

float SONG_BPS_MID = 100.0f / 60.0f;   // middle value of the beats per second
float SONG_BPS_RANGE = 80.0f / 60.0f;  // range up or down from the middle
float PLAY_DIST_MID = 50.0f; // middle value of the users distance for playing the song
float PLAY_DIST_RANGE = 50.0f; // range forwards or backwards from the middle
bool isPlaying = true;

// other variables
long lastTimeStep = 0;

void setup() {
  Serial.begin(9600);

  // servos
  servo_a.attach(11);
  servo_a.delayMode();  
  servo_a.write(90);

  servo_b.attach(13);
  servo_b.delayMode();  
  servo_b.write(90);

  servo_c.attach(9);
  servo_c.delayMode();  
  servo_c.write(90);

  // dist sensor
  pinMode(DIST_PIN_TRIG, OUTPUT);
  pinMode(DIST_PIN_ECHO, INPUT);

  // buzzers and tones
  for (int i = 0; i < BUZZER_COUNT; i++) {
    pinMode(BUZZER_PINS[i], OUTPUT);
    BUZZER_TONES[i].begin(BUZZER_PINS[i]);
  }

  lastTimeStep = millis();
}

void loop() {
  // ----- INPUTS -----
  // distance
  digitalWrite(DIST_PIN_TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(DIST_PIN_TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(DIST_PIN_TRIG, LOW);
  duration = pulseIn(DIST_PIN_ECHO, HIGH);
  distance = (duration * .0343) / 2;

  // ----- UPDATE -----
  long timeStep = millis();
  float deltaTime = (timeStep - lastTimeStep) / 1000.0f;
  updateSong(deltaTime);
  updateServos(deltaTime);

  // ----- DRAW -----
  drawTones();
  drawServos();

  lastTimeStep = timeStep;
  delay(10);
}

// updates the if playing and the song position
void updateSong(float dt) {
  // update if playing
  if (distance > PLAY_DIST_MID + PLAY_DIST_RANGE) {
    stopSongTimeStep += dt;
    if (stopSongTimeStep < SONG_STOP_CTDWN) {
      isPlaying = true;
    } else if (stopSongTimeStep < SONG_RESET_CTDWN) {
      isPlaying = false;
    } else {
      isPlaying = false;
      songTimeStep = 0;
      songPosition = 0;
    }
  } else {
    isPlaying = true;
    stopSongTimeStep = 0;
  }

  // update song position
  if (isPlaying) {
    songTimeStep += dt;

    float bps = SONG_BPS_MID;
    float dist = constrain(distance, PLAY_DIST_MID - PLAY_DIST_RANGE, PLAY_DIST_MID + PLAY_DIST_RANGE);
    float distRatio = (PLAY_DIST_MID - dist) / PLAY_DIST_RANGE;
    bps += SONG_BPS_RANGE * distRatio;
    float noteDuration = SONG_NOTE_DURATIONS[songPosition] / bps;

    if (songTimeStep >= noteDuration) {
      songTimeStep -= noteDuration;
      songPosition = (songPosition + 1) % SONG_POSITION_COUNT;
    }
  }
}

// outputs the current tones
void drawTones() {
  if (isPlaying) {
    for (int i = 0; i < BUZZER_COUNT; i++) {
      int note = SONG_NOTES[songPosition][i];
      if (note == NO_NOTE) {
        BUZZER_TONES[i].stop();
      } else {
        BUZZER_TONES[i].play(note);
      }
    }
  } else {
    for (int i = 0; i < BUZZER_COUNT; i++) {
      BUZZER_TONES[i].stop();
    }
  }
}

int val = 0;
void updateServos(float dt) {
  servo_a.tick();
  if (SONG_NOTES[songPosition][0] != -1) {
    servo_a.write(map(SONG_NOTES[songPosition][0], 330, 587, 90, 0));
  } else {
    servo_a.write(135);
  }

  servo_b.tick();
  if (SONG_NOTES[songPosition][1] != -1) {
    servo_b.write(map(SONG_NOTES[songPosition][1], 277, 554, 10, 90));
  } else {
    servo_b.write(0);
  }

  servo_c.tick();
  if (SONG_NOTES[songPosition][2] != -1) {
    servo_c.write(map(SONG_NOTES[songPosition][2], 165, 370, 80, 20));
  } else {
    servo_c.write(90);
  }


}

void drawServos() {
}
```

## Sources
- [Rafa's post](rafa-post)
- [Mint's post](mint-post)
- [Tone library](tone-lib)
- [SoftServo library](soft-servo-lib)


[rafa-post]: https://falicov.wordpress.com/2026/11/16/physical-computing-soundie/
[mint-post]: https://okayso.garden/posts/frog-choir/
[tone-lib]: https://github.com/bhagman/Tone
[soft-servo-lib]: https://github.com/GyverLibs/SoftServo