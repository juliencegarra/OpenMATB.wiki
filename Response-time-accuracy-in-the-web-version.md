# Response time accuracy in the web version

The web version runs in a browser, which adds delays that a lab computer running the desktop version controls
better. This page lists where the delays come from, how other experiment libraries deal with them, what OpenMATB
does, and how to set up a study.

## Where the latencies come from

A response time goes from the moment the stimulus appears on the screen to the moment the participant presses a
key or clicks. Several stages add delay between these real events and the times the software records.

| Stage | Typical delay | In OpenMATB response times |
|---|---|---|
| Scenario logic → drawing: the logic runs on a timer (every 8.3 ms), the drawing at the next display frame | 0–17 ms (60 Hz) | Excluded: response times start when the stimulus is drawn |
| Drawing → light on the screen: browser and system compositor, screen refresh, panel response | One to several frames, depends on the computer and screen | Not measured (no software can) |
| Key or button → browser: keyboard scanning and debouncing, USB polling | Depends on the device (desktop or laptop keyboard, mouse) | Not measured (no software can) |
| Browser → page: the page is busy (Pyodide, garbage collection, a heavy page) and handles the input later | 0 to tens of ms, variable | Excluded: the browser's own timestamp of the input is used (`event.timeStamp`) |
| Clock resolution: browsers round `performance.now()` for security | about 0.1 ms (Chrome), 1 ms (Firefox, Safari) | Negligible |
| Page paused: Firefox garbage collection, hidden tab | 0.1–1 s, occasional | Logged (`freeze` and `visibility` entries) so the affected periods can be excluded |

With a robot pressing a key when a stimulus appeared, Anwyl-Irvine et al. (2021) measured a total delay of the
recorded response times (screen, keyboard and software) of 71 to 87 ms on average depending on the platform, with a
standard deviation of 8 to 28 ms. This delay exists in every experiment software, desktop or web. It mostly shifts
all the response times of a participant by the same amount, so it biases comparisons between participants or
devices more than comparisons between conditions within a participant.

## How other libraries do it

They all use the browser clock (`performance.now()`). They differ in when they read it.

| Library | Start of the response time | End of the response time |
|---|---|---|
| jsPsych (v7) | When the keyboard listener starts, right after the stimulus is put in the page (not at the displayed frame); optionally the Web Audio clock for sounds | `performance.now()` in the `keydown` handler |
| jsPsych psychophysics plugin | Stimuli drawn in a `requestAnimationFrame` loop | As jsPsych |
| PsychoJS (PsychoPy online) | At the frame: `callOnFlip` / `logOnFlip` time-stamp at the `requestAnimationFrame` that renders the stimulus | `performance.now()` in the `keydown` handler |
| lab.js | At the frame (`requestAnimationFrame` timestamp) | The event's own timestamp (`event.timeStamp`), taken by the browser before the page handles it |

What the timing studies found:
- Bridges et al. (2020), with a Black Box Toolkit: online studies were slightly more variable than lab software.
  The precision of response times was under 10 ms for most packages in all browsers, and under 3.5 ms for PsychoPy.
  There was considerable variability between browser and operating system combinations.
- Anwyl-Irvine et al. (2021): no platform was the best in every condition. For display timing, Firefox showed the
  largest variance, and Chrome the least across devices and platforms.
- The jsPsych documentation sums up earlier studies: response times measured in JavaScript tend to be 10–40 ms
  longer than with lab software, with similar variance.
- Lukács & Gartus (2023): changing the display within a continuous `requestAnimationFrame` loop gives practically
  faultless display timing. That is how pyglet draws in the browser. Drawing images on a `<canvas>` element was
  less precise than changing the visibility or opacity of page elements, and OpenMATB draws on a (WebGL) canvas.

## What OpenMATB does

The response times to human inputs are measured like PsychoJS and lab.js:

- **Start**: when the first frame showing the stimulus is drawn (system monitoring failures). For communications,
  it is the clock tick when the audio message ends.
- **End**: the timestamp the browser gives to the key or click (`event.timeStamp`), even when the page handles the
  input later. On desktop, the time the input is handled.
- Both are converted to scenario time, so that pauses are excluded.

Responses from the automatic solver and the replay keep the scenario-time computation. Resource management and
tracking response times (return to the tolerance zone) are computed at each clock tick.

Measured in Chrome (automated test, 12 responses per condition). The error is against the browser timestamps of
the drawn frame and of the key event:

| Page | Naive method (first commits) | Current method |
|---|---|---|
| Idle | mean +4.8 ms, SD 4.1 ms, max 11.7 ms | mean 0.0 ms, SD 0.1 ms, max 0.2 ms |
| Busy (20 ms of computation every 40 ms) | mean +4.8 ms, SD 8.6 ms, max 31.4 ms | mean 0.0 ms, SD 0.1 ms, max 0.2 ms |

These figures cover what the software can measure. The screen and input device latencies come on top, as in any
software.

## Recommendations

For the participants:
- Use **Chrome or Edge**. Firefox pauses the page regularly (the start page warns about it; see
  `web_browser_check` in `config.ini`).
- Run the experiment **full screen** (the option on the start page). On Windows it often removes a frame of
  compositor delay and makes the display latency more stable.
- Close other tabs and applications. Plug in laptops (power saving slows the browser).
- Prefer a wired keyboard and mouse.

For the design and the analysis:
- Compare conditions **within participants**. Avoid interpreting absolute response times, or differences between
  participants who used different computers, below a few tens of milliseconds.
- Exclude or check the periods logged as `freeze` (page paused for more than 100 ms) and when the page was hidden.
- The session file records the browser and the system (`browser`, `os`, `useragent`). Use them as covariates, or
  to exclude unsupported configurations.
- For fine timing (EEG event-related potentials, differences of a few ms), use the **desktop version in the lab**,
  and calibrate the display latency with a photodiode against the triggers.

## Reporting the timing in a publication

Suggested wording for the Methods section of a publication: "The task was run in the web version of OpenMATB _[version]_ (Cegarra et al., 2020) in _[Chrome/Edge version]_, in full screen. Response times were measured with the browser's high-resolution clock. They ran from the drawing of the first frame displaying the stimulus to the timestamp the browser assigned to the key press, as in PsychoJS and lab.js. Display and keyboard latencies were not measured. They are typically several tens of milliseconds and mostly constant on a given computer (Anwyl-Irvine et al., 2021). Periods during which the page was paused for more than 100 ms or hidden, as logged by OpenMATB, were _[excluded/inspected]_."

Short version: "Response times were measured in the browser from the first frame displaying the stimulus to the browser timestamp of the key press (performance.now() clock); display and keyboard latencies, constant on a given computer, were not measured."

For desktop version: "Response times were computed by OpenMATB _[version]_ (Cegarra et al., 2020) as the difference between the scenario times of the stimulus onset and of the key press, which are updated once per display frame (_[60]_ Hz)."


## References

- Anwyl-Irvine, A., Dalmaijer, E. S., Hodges, N., & Evershed, J. K. (2021). Realistic precision and accuracy of
  online experiment platforms, web browsers, and devices. *Behavior Research Methods, 53*(4), 1407–1425.
  https://doi.org/10.3758/s13428-020-01501-5
- Bridges, D., Pitiot, A., MacAskill, M. R., & Peirce, J. W. (2020). The timing mega-study: comparing a range of
  experiment generators, both lab-based and online. *PeerJ, 8*, e9414. https://doi.org/10.7717/peerj.9414
- Henninger, F., Shevchenko, Y., Mertens, U. K., Kieslich, P. J., & Hilbig, B. E. (2022). lab.js: A free, open,
  online study builder. *Behavior Research Methods, 54*(2), 556–573. https://doi.org/10.3758/s13428-019-01283-5
- Lukács, G., & Gartus, A. (2023). Precise display time measurement in JavaScript for web-based experiments.
  *Behavior Research Methods, 55*(3), 1079–1093. https://doi.org/10.3758/s13428-022-01835-2
- jsPsych documentation, Timing accuracy. https://www.jspsych.org/latest/overview/timing-accuracy/