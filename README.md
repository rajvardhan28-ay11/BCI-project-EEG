# Controlling a Video Game Using Brainwaves (EEG)

A simple brain-computer interface that controls a car racing game without touching the keyboard. EEG signals are classified as **relaxed** or **attentive**, and each prediction is turned into a key press.

## How it works

1. A BioAmp EXG Pill picks up EEG signals through electrodes.
2. An Arduino sends the signal to a computer over USB.
3. Python filters it and extracts frequency features.
4. A Support Vector Machine predicts the player's state.
5. PyAutoGUI presses a key: **Space** for relaxed, **W** for attentive.

## Hardware

- BioAmp EXG Pill and BioAmp Cable
- Arduino board with USB cable
- Gel electrodes, or Brain BioAmp Band with electrode gel
- Jumper cables
- Skin preparation gel and wet wipes
- Laptop

## Files

| File | Purpose |
|---|---|
| `signal/signal.ino` | Arduino sketch that sends the EEG signal |
| `collect.py` | Records 5 minutes of data into `signal.csv` |
| `Prediction.ipynb` | Trains the model (Google Colab) |
| `prediction.py` | Live prediction and game control |
| `jaw_clench.py` | Jaw clench detection |
| `model.pkl`, `scaler.pkl` | Trained model and scaler |
| `sample.csv` | Sample recording |

## Setup

1. Upload `signal/signal.ino` using the Arduino IDE, then close the Serial Monitor.
2. Install the Python packages:
   ```bash
   pip install -r requirements.txt matplotlib
   ```
3. Set your COM port in `collect.py`, `prediction.py` and `jaw_clench.py`.

## Usage

1. Record relaxed and attentive data, running this several times for each state:
   ```bash
   python collect.py
   ```
2. Upload `signal.csv` to Colab and open `Prediction.ipynb`. Change the file name, set the labels to match your recording (0 = relaxed, 1 = attentive), and remove the `df.drop(df.index[...])` lines.
3. Download the new `model.pkl` and `scaler.pkl` into the project folder.
4. Start the controller and click on the game window:
   ```bash
   python prediction.py
   ```

## Safety

Run the laptop on battery, unplugged from the charger, while electrodes are attached.

## Credits and license

Based on [Umang-Bansal/BCI](https://github.com/Umang-Bansal/BCI) by Umang Bansal, released under the MIT License. Keep the `LICENSE` file with the code.
