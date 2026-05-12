# Ruffier Test App

A Kivy-based desktop app that walks the user through the Ruffier test, a simple stress test used to evaluate how well the heart handles physical strain. The app guides you through measuring your pulse, doing 30 squats, and measuring your pulse again, then calculates your Ruffier index and gives a readiness rating.

## About the Ruffier Test

The Ruffier test estimates cardiac fitness using three pulse readings:

1. **P1**: resting pulse (measured over 15 seconds)
2. **P2**: pulse right after 30 squats in 45 seconds
3. **P3**: pulse after a short rest

The Ruffier index is calculated as:

```
RI = (4 * (P1 + P2 + P3) - 200) / 10
```

A lower index means better heart performance. The interpretation depends on the user's age and follows the standard Ruffier table for ages 7 to 17.

## Features

* **Multi-screen navigation** using Kivy ScreenManager (5 screens total: Main, First, Second, Third, Result)
* **Live timer** for the 15-second pulse measurement
* **Animated squat counter** with a moving button to set the squat pace
* **Squats-remaining counter** that updates in real time
* **Age-aware result** with 5 fitness levels (low, satisfactory, average, higher than average, high)
* **Input validation** for numeric pulse and age fields

## Project Structure

```
ruffier-test/
├── main.py       # Kivy app entry point, all screens, navigation
├── ruffier.py    # Ruffier index calculation and result interpretation
├── runner.py     # Runner widget (animated squat pace button)
├── sits.py       # Sits widget (counts remaining squats)
├── instr.py      # Instruction texts shown on each screen
└── test.py       # Separate Kivy example (reading speed app), not part of the Ruffier flow
```

## Requirements

* Python 3.7 or higher
* Kivy 2.0 or higher

## Setup

1. Install Kivy:
   ```bash
   pip install kivy
   ```

2. Run the app:
   ```bash
   python3 main.py
   ```

## How to Use

1. **Main screen**: enter your name and age (must be between 7 and 17), then press "Start test".
2. **First screen**: press "Start" to begin the 15-second timer. While the timer runs, count your pulse. After 15 seconds, type the result into the field and press "Continue".
3. **Second screen**: press "Start" to begin the 30-squat exercise. Squat in time with the animated button. When done, the button changes to "Continue".
4. **Third screen**: measure your pulse twice in the next minute (first 15 seconds, then last 15 seconds of the minute). Enter both values and press "Finalize".
5. **Result screen**: see your Ruffier index and heart performance rating. Press "redo" to start over.

## Notes for Developers

* Pulse values must be enterable as integers (the app accepts numeric strings).
* For quicker testing, change `Sits(30)` and `Runner(total=30, ...)` in `main.py` to `Sits(3)` and `Runner(total=3, ...)`.
* The Ruffier table only covers ages 7 to 15, so anything 16 or 17 uses the same threshold as age 15.

## Author

**Linh**, 12th-grade student learning Python at Algorithmics.

* Email: aylinspaceu2@gmail.com
* GitHub: [@aylinph](https://github.com/aylinph)

## License

Released under the MIT License. See `LICENSE` for details.
