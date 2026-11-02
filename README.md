# Wavelength Division Multiplexing (WDM) Simulation

## Aim 
To simulate a WDM system using Python and analyze channel separation and insertion loss.

## Apparatus/Software Required
	Python (NumPy)
	Google Colab or Jupyter Notebook

## Theory
	WDM allows multiple optical signals at different wavelengths to be transmitted simultaneously over a single fiber.
	Channel spacing determines spectral efficiency and crosstalk.
	Insertion loss is the reduction in signal power due to multiplexing/demultiplexing.

## Formula:
"Insertion Loss (dB)"=P_in-P_out
"Channel Spacing"=Δλ

## 1
## Setup Environment
Info
Prepare Python environment for simulation.
	Import NumPy and Matplotlib
	Define channel wavelengths and powers

## 2
## Define WDM Parameters
Specify input wavelengths and powers.
Example: λ = [1550, 1552, 1554] nm, Pin = -2 dBm
	Choose 3 channels
	Assign equal input power

## 3
## Calculate Output Power
Simulate insertion loss for each channel.
Insertion Loss = Pin - Pout
	Assume ~1 dB loss per channel
	Compute Pout

## 4
## Plot WDM Spectrum
Visualize channel separation.
	Use Matplotlib to plot wavelength vs power
	Label each channel peak

## 5
## Analyze Results
Success
Interpret the simulation output.
	Channels separated with ~1–2 dB insertion loss
	Verify spacing Δλ = 2 nm



## Python Code 
```
import numpy as np
import matplotlib.pyplot as plt

# -----------------------------
# PARAMETERS
# -----------------------------
num_channels = 4
center_wavelength = 1550   # nm
channel_spacing = 0.89  # nm (can vary this!)
bandwidth = 0.27           # spectral width of each channel

# wavelength axis
wavelength = np.linspace(1545, 1555, 2000)

# -----------------------------
# GENERATE CHANNELS
# -----------------------------
channels = []

for i in range(num_channels):
    lambda_i = center_wavelength + (i - num_channels//2) * channel_spacing

    # Gaussian spectrum for each channel
    spectrum = np.exp(-((wavelength - lambda_i)**2) / (2 * bandwidth**2))

    channels.append(spectrum)

# -----------------------------
# MULTIPLEXED SIGNAL
# -----------------------------
wdm_signal = np.sum(channels, axis=0)

# -----------------------------
# PLOTS
# -----------------------------

# Individual channels
plt.figure()
for i, ch in enumerate(channels):
    plt.plot(wavelength, ch, linestyle='--', label=f'Ch {i+1}')
plt.xlabel("Wavelength (nm)")
plt.ylabel("Power")
plt.title("Individual WDM Channels")
plt.legend()
plt.grid()
plt.show()

# Combined WDM signal
plt.figure()
plt.plot(wavelength, wdm_signal)
plt.xlabel("Wavelength (nm)")
plt.ylabel("Power")
plt.title("Multiplexed WDM Signal")
plt.grid()
plt.show()

spacings = [0.9, 1.8, 1.3]

plt.figure()

for spacing in spacings:
    channels = []

    for i in range(num_channels):
        lambda_i = center_wavelength + (i - num_channels//2) * spacing
        spectrum = np.exp(-((wavelength - lambda_i)**2) / (2 * bandwidth**2))
        channels.append(spectrum)

    wdm_signal = np.sum(channels, axis=0)
    plt.plot(wavelength, wdm_signal, label=f'Spacing = {spacing} nm')

plt.xlabel("Wavelength (nm)")
plt.ylabel("Power")
plt.title("Effect of Channel Spacing in WDM")
plt.legend()
plt.grid()
plt.show()
```

## Sample Output
<img width="567" height="455" alt="image" src="https://github.com/user-attachments/assets/2be0141b-710e-4f69-9541-ba5ace89e887" />
<img width="567" height="455" alt="image" src="https://github.com/user-attachments/assets/d70aad4c-a1fd-4756-9f76-504deada9602" />
<img width="567" height="455" alt="image" src="https://github.com/user-attachments/assets/d07a9f4e-17d5-4df9-9f15-716bb7df4ce5" />


## Result 
The WDM system was successfully simulated using Python. Three optical channels at 1550 nm, 1552 nm, and 1554 nm were multiplexed with a channel spacing of 2 nm. An insertion loss of 1 dB per channel resulted in an output power of −3 dBm for each channel. The plotted spectrum clearly shows the separation of the three WDM channels.
