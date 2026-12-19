# EXPT-3-SSB-SC-AM-MODULATOR-AND-DEMODULATOR
Simulation of SSB-SC AM modulator and demodulator using SCILAB. Demonstrates the generation of a Single Sideband Suppressed Carrier signal by selecting one sideband and recovering the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
SSB-SC-AM MODULATOR AND DEMODULATOR  
To write a program to perform SSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: The baseband signal that will be modulated. 
 Carrier Signal: A high-frequency signal used for modulation. 
 Analytic Signal: Constructed using the Hilbert transform to get the in-phase and 
quadrature components. 
3. SSBSC Modulation: 
 Modulated Signal: Create the SSBSC signal using the in-phase and quadrature 
components, modulated by the carrier. 
4. SSBSC Demodulation: 
 Mixing: Multiply the SSBSC signal with the carrier to retrieve the message signal. 
 Low-pass Filtering: Apply a low-pass filter to remove high-frequency components 
and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, SSBSC modulated signal, and the recovered signal after 
demodulation. 
# PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# TABULATION 
<img width="1280" height="593" alt="image" src="https://github.com/user-attachments/assets/827d28b4-78c9-43b5-bca5-9d68bdd306d9" />



# CALCULATION 
<img width="1506" height="1600" alt="image" src="https://github.com/user-attachments/assets/9005845c-009f-402d-957d-04ab72a6576c" />



# MODEL GRAPH 
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/56ba4954-5554-4df3-8b16-f31ee4ea93e4" />
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/77f5b875-4419-41be-9a40-27cc3d02935a" />


# RESULT
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/37e07eac-84c4-4e40-b7ab-4ab12ff84b86" />

