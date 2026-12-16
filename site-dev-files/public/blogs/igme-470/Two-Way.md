# Project Two-Way

[image to come]

For our final project [Rafa][rafa-post], [Mint][mint-post], and I created a fun console with a lot of inputs. On the screen dysplays the values of the various inputs and the desired values as well. When all the values are correct and you press the big red button, something crazy may happen!

[WIP]

## Video

[WIP]

## Arduino Code
``` arduino
#include <Arduino_JSON.h>
#include <SimpleWebSerial.h>
SimpleWebSerial WebSerial;

// outputs
#define PIN_LED_0 9
#define PIN_LED_1 10
#define PIN_LED_2 11

/*
  0 to 255 - solid color
  < 1 - pulse rate in ms
*/
const int PINS_LED_COUNT = 3;
const int PINS_LED[] = { PIN_LED_0, PIN_LED_1, PIN_LED_2 };
int pulseState = -1000;
float LED_VAL_DIFF = 50;
float ledVals[] = { 0, 0, 0 };
float ledValsChange[] = { 0, 0, 0 };
int ledValsDirection[] = { 0, 0, 0 };

// inputs
#define PIN_BTN_1 1
#define PIN_BTN_2 2
#define PIN_BTN_3 3
#define PIN_BTN_FINAL A3
#define PIN_SWITCH A2
#define PIN_SLIDER A1
#define PIN_DIAL A0

const int PINS_BTN_COUNT = 4;
const int PINS_BTN[] = { PIN_BTN_1, PIN_BTN_2, PIN_BTN_3, PIN_BTN_FINAL };
int btnStates[] = { HIGH, HIGH, HIGH, HIGH };
int switchState = HIGH;
int sliderVal = 0;
int dialVal = 0;

int lastTimeStep = 0;

void setup() {
  Serial.begin(57600);
  WebSerial.on("EVENT-LED-STATE", changeLEDState);

  for (int i = 0; i < PINS_LED_COUNT; i++) {
    pinMode(PINS_LED[i], OUTPUT);
  }

  for (int i = 0; i < PINS_BTN_COUNT; i++) {
    pinMode(PINS_BTN[i], INPUT_PULLUP);
  }
  pinMode(PIN_SWITCH, INPUT_PULLUP);
  pinMode(PIN_SLIDER, INPUT);
  pinMode(PIN_DIAL, INPUT);

  switchState = digitalRead(PIN_SWITCH);
  sliderVal = analogRead(PIN_SLIDER);
  dialVal = analogRead(PIN_DIAL);

  sendSwitchChange(false);
  sendSliderChange(sliderVal);
  sendDialChange(dialVal);

  lastTimeStep = millis();
}

void loop() {
  // inputs
  // buttons
  for (int i = 0; i < PINS_BTN_COUNT; i++) {
    int newBtnState = digitalRead(PINS_BTN[i]);
    if (newBtnState == LOW && newBtnState != btnStates[i]) {
      sendButtonDown(PINS_BTN[i]);
    }
    btnStates[i] = newBtnState;
  }
  // switch
  int newSwitchState = digitalRead(PIN_SWITCH);
  if (newSwitchState != switchState) {
    sendSwitchChange(switchState == HIGH);
  }
  switchState = newSwitchState;
  // slider
  int newSliderVal = analogRead(PIN_SLIDER);
  if (newSliderVal != sliderVal) {
    sendSliderChange(newSliderVal);
  }
  sliderVal = newSliderVal;
  // dial
  int newDialVal = analogRead(PIN_DIAL);
  if (newDialVal != dialVal) {
    sendDialChange(newDialVal);
  }
  dialVal = newDialVal;

  // update
  WebSerial.check();
  int ts = millis();
  float dt = (ts - lastTimeStep) / 1000.0f;
  updateLED(dt);

  // draw
  drawLED();

  lastTimeStep = ts;
  delay(10);
}

void updateLED(float dt) {
  if (pulseState >= 0) {
    Serial.println("logged");
    for (int i = 0; i < PINS_LED_COUNT; i++) {
      ledVals[i] = pulseState;
      ledValsDirection[i] = 0;
      ledValsChange[i] = 0;
    }
    return;
  }

  float deltaVal = -255.0f / (pulseState / 1000.0f) * dt;
  for (int i = 0; i < PINS_LED_COUNT; i++) {
    if (i != 0 && ledValsChange[i - 1] < LED_VAL_DIFF) {
      break;
    }

    if (ledValsDirection[i] == 0) {
      ledValsDirection[i] = 1;
    }

    ledValsChange[i] += deltaVal;
    ledVals[i] += deltaVal * ledValsDirection[i];
    if (ledVals[i] > 255) {
      ledValsDirection[i] = -1;
      ledVals[i] -= 255 - ledVals[i];
    } else if (ledVals[i] < 0) {
      ledValsDirection[i] = 1;
      ledVals[i] -= ledVals[i];
    }
  }
}

void drawLED() {
  for (int i = 0; i < PINS_LED_COUNT; i++) {
    analogWrite(PINS_LED[i], (int)ledVals[i]);
  }
}

void changeLEDState(JSONVar intVal) {
  int newState = intVal;
  if (newState > 255) {
    return;
  }
  pulseState = newState;
}

void sendButtonDown(int pinNum) {
  switch (pinNum) {
    case PIN_BTN_1:
      sendButtonDown1();
      break;
    case PIN_BTN_2:
      sendButtonDown2();
      break;
    case PIN_BTN_3:
      sendButtonDown3();
      break;
    case PIN_BTN_FINAL:
      sendButtonDownFinal();
      break;
    default:
      return;
  }
}

void sendButtonDown1() {
  WebSerial.sendEvent("EVENT-BTN-DOWN-1");
}

void sendButtonDown2() {
  WebSerial.sendEvent("EVENT-BTN-DOWN-2");
}

void sendButtonDown3() {
  WebSerial.sendEvent("EVENT-BTN-DOWN-3");
}

void sendButtonDownFinal() {
  WebSerial.sendEvent("EVENT-BTN-DOWN-FINAL");
}

void sendSwitchChange(bool value) {
  WebSerial.send("EVENT-SWITCH-CHANGED", value);
}

void sendSliderChange(int value) {
  WebSerial.send("EVENT-SLIDER-CHANGED", value);
}

void sendDialChange(int value) {
  WebSerial.send("EVENT-DIAL-CHANGED", value);
}
```

## Web Code
``` html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <script type="module">
    import { setupSerialConnection } from "https://unpkg.com/simple-web-serial@1.4.1/dist/index.esm.mjs";

    const LINKS = [
      // 'https://google.com',
      "https://www.instagram.com/reels/",
      "https://www.google.com/search?q=men+kissing&udm=2",
      "https://www.youtube.com/shorts/",
      "http://23.25.52.58/mjpg/video.mjpg",
      "https://tenor.com/search/explosion-gifs",
      "https://c.tenor.com/IXjkWPSMxFIAAAAd/tenor.gif",
    ]

    const connection = setupSerialConnection({
      requestAccessOnPageLoad: true
      // requestAccessOnPageLoad: false
    });

    const STATE = {
      WAITING: 0,
      RUNNING: 1,
      END: 2
    }

    let state = STATE.WAITING;
    const threshold = 0.03;

    // elements and their values
    const stagelights = document.querySelector('stagelights');

    const powerElem = document.querySelector('power');

    const dialElem = document.querySelector('dial');
    const desiredDial = Math.random();
    let dialValue = 0;

    const sliderElem = document.querySelector('slider');
    const desiredSlider = Math.random();
    let sliderValue = 0;

    const numberElem = document.querySelector('number');
    const desiredNumber = 213;
    // Math.floor(Math.random() * 3 + 1) * 100 +
    // Math.floor(Math.random() * 3 + 1) * 10 +
    // Math.floor(Math.random() * 3 + 1);
    let numberValue = 0;
    console.log(desiredNumber);

    let start;
    const loop = (now) => {
      if (start === undefined) start = now;
      const dt = now - start;

      if (state === STATE.RUNNING) {

      }


      requestAnimationFrame(loop)
    };

    const keypadBtnDown = (btnNum) => {
      numberValue = (numberValue * 10 + btnNum) % 1000;
      numberElem.innerHTML = ("" + numberValue).padStart(3, "0");
    };

    const finalBtnDown = () => {
      const sliderMin = desiredSlider - threshold;
      const sliderMax = desiredSlider + threshold;

      console.log(desiredDial, dialValue);
      console.log(desiredNumber, numberValue);
      console.log(desiredSlider, sliderValue);

      // window.open(LINKS[Math.floor(LINKS.length * Math.random())]);

      if (numberValue === desiredNumber &&
        (
          Math.abs(dialValue - desiredDial) < threshold ||
          Math.abs(dialValue - desiredDial - 1) < threshold ||
          Math.abs(dialValue - desiredDial + 1) < threshold
        ) &&
        sliderValue > sliderMin && sliderValue < sliderMax) {
        // put what happens when correct values
        window.open(LINKS[Math.floor(LINKS.length * Math.random())]);
      }
      else {
        // put what happens when an incorrect value
      }
    };

    const init = () => {
      connection.on('EVENT-BTN-DOWN-1', () => { keypadBtnDown(1); });
      connection.on('EVENT-BTN-DOWN-2', () => { keypadBtnDown(2); });
      connection.on('EVENT-BTN-DOWN-3', () => { keypadBtnDown(3); });

      connection.on('EVENT-BTN-DOWN-FINAL', finalBtnDown);

      connection.on('EVENT-SLIDER-CHANGED', v => {
        sliderValue = 1 - (v / 1023)
        sliderElem.style.setProperty('--value', sliderValue)
      })

      connection.on('EVENT-DIAL-CHANGED', v => {
        dialValue = v / 1023
        dialElem.style.setProperty('--value', dialValue)
      })

      connection.on('EVENT-SWITCH-CHANGED', v => {
        console.log("switch - " + v);
        if (v == false) {
          // turn off lights, reset?
          state == STATE.WAITING;
          powerElem.setAttribute('on', false);
          stagelights.setAttribute('on', false);
          sliderElem.style.setProperty('--target', 0);
          dialElem.style.setProperty('--target', 0);
        } else {
          // TURN ON THE LIGHTS N SHIT
          state = STATE.RUNNING;
          powerElem.setAttribute('on', true);
          stagelights.setAttribute('on', true);
          sliderElem.style.setProperty('--target', desiredSlider);
          dialElem.style.setProperty('--target', desiredDial);
        }
      })

      sliderElem.style.setProperty('--target', 0);
      dialElem.style.setProperty('--target', 0);

      // state = STATE.RUNNING;
      // powerElem.setAttribute('on', true);
      // stagelights.setAttribute('on', true);
      // sliderElem.style.setProperty('--target', Math.random());

      requestAnimationFrame(loop)
    };

    init()
  </script>
  <style>
    body {
      height: 100vh;
      margin: 0;
      display: flex;
      flex-direction: column;
      align-items: center;

      background: linear-gradient(burlywood -1em, oklch(from burlywood calc(l - .5) calc(c - .04) h) 35%, #222 35%, #111 100%);
    }

    stagelights {
      position: absolute;
      width: 100%;
      height: 100%;
      z-index: 100;

      backdrop-filter: blur(.5em);
      background: radial-gradient(circle at center, transparent -200%, black 100%);

      &[on=true] {
        backdrop-filter: blur(0em);
        background: radial-gradient(circle at center, transparent 10%, black 130%);
      }
    }

    wall {
      flex: 1;
      display: flex;
      justify-content: center;

      window {
        border: .6em solid #555;
        border-bottom: .6em solid #444;
        border-top: .6em solid #444;
        margin-top: .5em;
        margin-bottom: 2em;
        aspect-ratio: 16/9;
        background-color: aqua;
        background: url("http://99.114.240.169:8080/cam_1.cgi") #222;
        background-size: contain;
        background-repeat: no-repeat;
        background-position: center;

        filter: drop-shadow(0 .4em 0em #333) drop-shadow(0 0 .25em rgba(0, 0, 0, 0.3)) drop-shadow(0 1em 1.5em rgba(0, 0, 0, 0.4));
      }
    }

    box {
      background-color: #666;
      flex: 2;

      display: grid;

      width: 70%;

      grid-template-columns: .5fr 1fr;
      grid-template-rows: 1fr 2fr;

      padding: 2em;
      padding-inline: 3em;

      overflow: clip;

      gap: 1em;
      column-gap: 2em;

      border-radius: 1em;
      margin-bottom: 2.5em;
      filter: drop-shadow(0 2em 0 #444)
    }

    power {
      --on: oklch(from orangered calc(l + .3) calc(c + .15) h);
      --off: oklch(from orangered calc(l - .35) calc(c - .25) h);
      /* --on: var(--off); */
      display: grid;
      justify-content: start;
      /* aspect-ratio: 1/1; */

      ledbase {
        z-index: 0;
        grid-area: 1/1;
        margin: 1em;
        border-radius: 100%;
        aspect-ratio: 1/1;
        background-color: #444;
        filter: drop-shadow(0 .5em 0em #333) drop-shadow(0 0 .25em rgba(0, 0, 0, 0.3)) drop-shadow(0 1em 1.5em rgba(0, 0, 0, 0.4));
      }

      led {
        z-index: 1;
        grid-area: 1/1;
        border-radius: 100%;
        /* outline: 1em grey solid; */
        margin: 2em;
        aspect-ratio: 1/1;
        background: radial-gradient(black -100%, var(--off) 100%);
      }

      &[on=true] led {
        background: radial-gradient(var(--on) 0%, black 300%);
        filter: drop-shadow(0 0 2em orangered) blur(.25em);
        mix-blend-mode: color-dodge;
      }
    }

    dial {
      --value: 0.4;
      --target: 0.6;

      --on: greenyellow;
      --off: transparent;

      grid-area: 2 / 2 / 4 / 2;

      /* aspect-ratio: 1/1; */

      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      justify-content: start;
      position: relative;
      width: 100%;
      margin: .5em;

      dialbase {
        justify-self: stretch;
        grid-area: 1/1/1/4;
        width: 100%;
        background-color: #444;
        border-radius: 2em;
        filter: drop-shadow(0 .5em 0em #333) drop-shadow(0 0 .25em rgba(0, 0, 0, 0.3)) drop-shadow(0 1em 2em rgba(0, 0, 0, 0.7));
      }

      facebase {
        grid-area: 1/2;
        margin: 2em;
        /* aspect-ratio: 1/1; */
        background: radial-gradient(circle at center, #333 0%, black 100%);
        outline: .5em solid #222;
        filter: blur();
        border-radius: 100%;
      }

      face {
        grid-area: 1/2;
        margin: 2em;
        aspect-ratio: 1/1;
        border-radius: 100%;
        background: conic-gradient(var(--on) 0deg calc(var(--value) * 100%),
            var(--off) calc(var(--value) * 100%) 360deg);
        mix-blend-mode: color-dodge;
        filter: drop-shadow(0 0 2em lime);
      }

      target {
        margin: 0 auto;
        grid-area: 1/2;
        width: 1em;
        height: 100%;
        transform: translate(0%, 0%) rotate(calc(var(--target) * 360deg));

        &::after {
          content: '';
          display: block;
          position: relative;
          top: .25em;
          border-radius: 100%;
          width: 1em;
          height: 1em;
          mix-blend-mode: color-dodge;
          background-color: lime;
          filter: drop-shadow(0 0 .5em lime);
        }
      }
    }

    slider {
      --value: 0.4;
      --target: 0.6;

      --on: lightblue;
      --off: transparent;

      grid-area: 2 / 1 / 4 / 1;

      display: grid;
      align-items: center;
      justify-items: center;
      position: relative;
      margin: .5em;

      sliderbase {
        grid-area: 1/1;
        width: 100%;
        height: 100%;
        padding: 0em;
        /* background: radial-gradient(transparent 0% 60%, black 60% 100%); */
        background-color: #444;
        border-radius: 2em;
        filter: drop-shadow(0 .5em 0em #333) drop-shadow(0 0 .25em rgba(0, 0, 0, 0.3)) drop-shadow(0 1em 2em rgba(0, 0, 0, 0.7));
      }

      railbase {
        grid-area: 1/1;
        width: calc(100% - 2em);
        height: calc(100% - 2em);
        border-radius: 1em;
        filter: blur(0);
        background: radial-gradient(circle at center, #333 0%, black 150%);
      }

      rail {
        grid-area: 1/1;
        width: calc(100% - 2em);
        height: calc(100% - 2em);
        border-radius: 1em;
        /* padding: 1em; */
        /* height: 100%; */
        mix-blend-mode: color-dodge;
        background: linear-gradient(0deg, var(--on) 0 calc(var(--value) * 100%), var(--off) calc(var(--value) * 100%));
        filter: drop-shadow(0 0 2em var(--on));
      }

      doodad {
        grid-area: 1/1;
        position: absolute;
        right: 0;
        top: calc(100% - var(--target) * 100%);
        transform: translate(0%, -50%);
        width: 1em;
        height: 1em;
        border-radius: 100%;
        background-color: aqua;
        mix-blend-mode: color-dodge;
        filter: drop-shadow(0 0 .5em aqua);
      }
    }

    numbercode {
      grid-area: 1 / 2;
      font-size: 10rem;
      text-align: center;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Courier New', Courier, monospace;

      color: orangered;
      border-radius: 2em;
      background: radial-gradient(circle at center, #222 0%, black 150%);

      filter: drop-shadow(0 .4rem 0em #222) drop-shadow(0 0 .25rem rgba(0, 0, 0, 0.3)) drop-shadow(0 1rem 1.5rem rgba(0, 0, 0, 0.4));

      number {
        width: 100%;
        height: 100%;
        border-radius: 2em;
        mix-blend-mode: color-dodge;
        outline: .5rem solid orangered;
        outline-offset: -1rem;
        filter: drop-shadow(0 0 1rem orangered);
      }
    }
  </style>
</head>

<body>
  <stagelights></stagelights>
  <wall>
    <window></window>
  </wall>
  <box>
    <power>
      <ledbase></ledbase>
      <led></led>
    </power>
    <dial>
      <dialbase></dialbase>
      <facebase></facebase>
      <face></face>
      <target></target>
    </dial>
    <slider>
      <sliderbase></sliderbase>
      <railbase></railbase>
      <rail></rail>
      <doodad></doodad>
    </slider>
    <numbercode>
      <number>000</number>
    </numbercode>
  </box>
</body>

</html>
```

## Sources
- [Rafa's Post][rafa-post]
- [Mint's Post][mint-post]
- [SimpleWebSerial library][serial-lib]

[rafa-post]: https://falicov.wordpress.com/2026/12/14/physical-computing-final-two-way/
[mint-post]: https://okayso.garden/tag/igme470/
[serial-lib]: https://fmgrafikdesign.gitbook.io/simplewebserial