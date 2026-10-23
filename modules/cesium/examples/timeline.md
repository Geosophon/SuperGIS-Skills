# timeline

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/timeline/main.js`

## 页面

```html
<style>
  @import url(../templates/bucket.css);

  body {
    background: var(--bg-dark);
    padding: 1rem;
  }
  h2 {
    font-size: 1.8em;
    font-weight: bold;
  }

  #timelineAndAnimation {
    display: block;
    clear: both;
    position: relative;
    top: 0;
    left: 0;
    width: 90%;
    height: 132px;
    margin: 20px auto 0;
    border-bottom: 1px solid #888;
  }

  .myAnimation {
    display: block;
    position: absolute;
    bottom: 0;
    left: 0;
    width: 169px;
    height: 111px;
    -webkit-transition: none;
    -webkit-transition-duration: 0;
    -moz-transition: none;
    -moz-transition-duration: 0;
    transition: none;
    transition-duration: 0;
  }

  .myTimeline {
    display: block;
    position: absolute;
    bottom: -1px;
    left: 169px;
    right: 0;
    height: 59px;
    overflow: hidden;
  }

  .form {
    margin: 1rem 0;
    display: grid;
    grid-template-columns: repeat(3, auto);
    justify-content: start;
    align-items: center;
    gap: 0.5em;

    .input-group {
      display: contents;
    }

    label {
      font-weight: bold;
      justify-self: end;
    }
  }

  .info {
    font-family: monospace;
  }

  .end-before-start {
    display: none;
    font-weight: bold;
    color: #f00;
  }

  .usage {
    display: block;
    float: right;
    width: 250px;
    padding: 7px;
    border: solid 1px #aaa;
    border-radius: 5px;
    margin: 10px 15px;
  }

  .usage h2 {
    margin: 0 0 5px;
    padding: 0;
    border-bottom: solid 1px #aaa;
    text-align: center;
  }
</style>
<div id="loadingOverlay"><h1>Loading...</h1></div>
<div>
  <h2>Timeline Demo</h2>
  <div class="usage">
    <h2>Usage</h2>
    <p>
      The following mouse actions are available on the time bar itself, inside
      the area with the tic marks and time labels. All dragging is horizontal,
      not vertical.
    </p>
    <table>
      <tr>
        <td class="action">Left-click</td>
        <td>Jump to time</td>
      </tr>
      <tr>
        <td class="action">Left-drag</td>
        <td>Scroll through time</td>
      </tr>
      <tr>
        <td class="action">Right-drag</td>
        <td>Zoom</td>
      </tr>
      <tr>
        <td class="action">Wheel-spin</td>
        <td>Zoom</td>
      </tr>
      <tr>
        <td class="action">Middle-drag</td>
        <td>Pan, only after zooming in.</td>
      </tr>
    </table>
  </div>
  <p>
    This is a simple demo of the Cesium Timeline widget. Select a start and end
    date below to set the start and end dates of the timeline. You can click on
    the time bar to jump to the time at that location. You can also click and
    drag the mouse back and forth to change time dynamically. The current time
    is shown as Tick position in the info below. You can also use the mouse
    wheel to zoom in and out, dynamically adjusting the visible time span. The
    colored bars show the ability to specify important intervals of time.
  </p>
  <div class="form">
    <div class="input-group">
      <label>Start time</label>
      <input type="date" class="start-date" />
      <input type="time" name="start-time" class="start-time" />
    </div>
    <div class="input-group">
      <label>End time</label>
      <input type="date" class="end-date" />
      <input type="time" name="end-time" class="end-time" />
    </div>
  </div>
  <div class="end-before-start" style="display: none">
    End date cannot be before the start.
  </div>
  <div class="info">
    <p>Visible Timespan: <span id="formatted">(none)</span></p>
    <p class="end-before-start">ERROR: Start time must come before end time.</p>
    <p>Tick position: <span id="mousePos"></span></p>
  </div>
</div>

<div id="timelineAndAnimation">
  <div id="time1" class="myTimeline"></div>
  <div id="animationWidget" class="myAnimation"></div>
</div>
```

## 脚本

```js
// @ts-nocheck

import {
  defined,
  Clock,
  ClockRange,
  Timeline,
  TimeInterval,
  JulianDate,
  Color,
  ClockViewModel,
  AnimationViewModel,
  Animation,
} from "cesium";

const today = JulianDate.now();
const tomorrow = JulianDate.addDays(today, 1, new JulianDate());
let startDatePart = JulianDate.toIso8601(today).slice(0, 10);
let endDatePart = JulianDate.toIso8601(tomorrow).slice(0, 10);
let startTimePart = "00:00";
let endTimePart = "00:00";

let timeline,
  clock,
  endBeforeStart,
  containerElement,
  animationViewModel,
  animation;

function updateScrubTime(julianDate) {
  document.getElementById("mousePos").innerHTML = `${timeline.makeLabel(
    julianDate,
  )}`;
}

function handleSetTime(e) {
  if (defined(timeline)) {
    const scrubJulian = e.timeJulian;
    clock.shouldAnimate = false;
    clock.currentTime = scrubJulian;
    updateScrubTime(scrubJulian);
  }
}

function spanToString(span) {
  let spanUnits = "sec";
  if (span > 31536000) {
    span /= 31536000;
    spanUnits = "years";
  } else if (span > 2592000) {
    span /= 2592000;
    spanUnits = "months";
  } else if (span > 604800) {
    span /= 604800;
    spanUnits = "weeks";
  } else if (span > 86400) {
    span /= 86400;
    spanUnits = "days";
  } else if (span > 3600) {
    span /= 3600;
    spanUnits = "hours";
  } else if (span > 60) {
    span /= 60;
    spanUnits = "minutes";
  }
  return `${span.toString()} ${spanUnits}`;
}

function handleSetZoom(e) {
  document.getElementById("formatted").innerHTML =
    `<br/>Start: ${timeline.makeLabel(e.startJulian)}` +
    `<br/>&nbsp;Stop: ${timeline.makeLabel(e.endJulian)}` +
    `<br/>&nbsp;Span: ${spanToString(
      e.totalSpan,
    )}<br/>&nbsp;&nbsp;Tic: ${spanToString(e.mainTicSpan)}`;
  updateScrubTime(clock.currentTime);
}

function makeTimeline(startJulian, scrubJulian, endJulian) {
  clock = new Clock({
    startTime: startJulian,
    currentTime: scrubJulian,
    stopTime: endJulian,
    clockRange: ClockRange.LOOP_STOP,
    multiplier: 60,
    shouldAnimate: true,
  });

  timeline = new Timeline("time1", clock);
  timeline.addEventListener("settime", handleSetTime, false);
  timeline.addEventListener("setzoom", handleSetZoom, false);

  timeline.addTrack(
    new TimeInterval({
      start: startJulian,
      stop: JulianDate.addSeconds(startJulian, 60 * 60, new JulianDate()),
    }),
    8,
    Color.RED,
    new Color(0.55, 0.55, 0.55, 0.25),
  );

  timeline.addTrack(
    new TimeInterval({
      start: JulianDate.addSeconds(endJulian, -60 * 60, new JulianDate()),
      stop: endJulian,
    }),
    8,
    Color.LIME,
  );

  const middle = JulianDate.secondsDifference(endJulian, startJulian) / 4;
  timeline.addTrack(
    new TimeInterval({
      start: JulianDate.addSeconds(startJulian, middle, new JulianDate()),
      stop: JulianDate.addSeconds(startJulian, middle * 3, new JulianDate()),
    }),
    8,
    Color.DEEPSKYBLUE,
    new Color(0.55, 0.55, 0.55, 0.25),
  );

  const clockViewModel = new ClockViewModel(clock);
  animationViewModel = new AnimationViewModel(clockViewModel);
  animation = new Animation(
    document.getElementById("animationWidget"),
    animationViewModel,
  );

  function tick() {
    const time = clock.tick();
    updateScrubTime(time);
    requestAnimationFrame(tick);
  }
  tick();
}

// Adjust start/end dates in reaction to any input changes
function newDatesSelected() {
  let startJulian, endJulian;

  if (startDatePart && startTimePart) {
    startJulian = JulianDate.fromIso8601(`${startDatePart}T${startTimePart}Z`); // + 'Z' for UTC
  }
  if (endDatePart && endTimePart) {
    endJulian = JulianDate.fromIso8601(`${endDatePart}T${endTimePart}Z`);
  }

  if (startJulian && endJulian) {
    if (JulianDate.secondsDifference(endJulian, startJulian) < 0.1) {
      endBeforeStart.style.display = "block";
      containerElement.style.visibility = "hidden";
    } else {
      endBeforeStart.style.display = "none";
      containerElement.style.visibility = "visible";
      if (!timeline) {
        makeTimeline(startJulian, startJulian, endJulian);
      }
      clock.startTime = startJulian;
      clock.stopTime = endJulian;
      timeline.zoomTo(startJulian, endJulian);
    }
  }
}

window.addEventListener(
  "resize",
  function () {
    timeline.resize();
    animation.resize();
  },
  false,
);

function setupPage() {
  endBeforeStart = document.querySelector(".end-before-start");
  containerElement = document.getElementById("timelineAndAnimation");

  const startDate = document.querySelector(".start-date");
  const startTime = document.querySelector(".start-time");
  const endDate = document.querySelector(".end-date");
  const endTime = document.querySelector(".end-time");
  startDate.addEventListener("change", (e) => {
    startDatePart = e.target.value;
    newDatesSelected();
  });
  startTime.addEventListener("change", (e) => {
    startTimePart = e.target.value;
    newDatesSelected();
  });
  endDate.addEventListener("change", (e) => {
    endDatePart = e.target.value;
    newDatesSelected();
  });
  endTime.addEventListener("change", (e) => {
    endTimePart = e.target.value;
    newDatesSelected();
  });

  startDate.value = startDatePart;
  startTime.value = startTimePart;
  endDate.value = endDatePart;
  endTime.value = endTimePart;
  newDatesSelected();
}

setupPage();
```
