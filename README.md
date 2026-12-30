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
# CODE
<pre>
am = 5;
fm = 200;
ac = 10;
fc = 2000;
fs = 20000;
t = 0:1/fs:2/fm;

em1 = am * cos(1.57 - (2 * %pi * fm * t));
em2 = am * cos(2 * %pi * fm * t);
ec1 = ac * cos(1.57 - (2 * %pi * fc * t));
ec2 = ac * cos(2 * %pi * fc * t);

subplot(4,1,1);
plot(t, em1);
title("Message Signal");
xlabel("Time (s)");
ylabel("Amplitude");

subplot(4,1,2);
plot(t, ec1);
title("Carrier Signal");
xlabel("Time (s)");
ylabel("Amplitude");

dsb1 = em1 .* ec1;
dsb2 = em2 .* ec2;
lsb = dsb1 + dsb2;

subplot(4,1,3);
plot(t, lsb);
title("SSB-SC Lower Sideband (LSB)");
xlabel("Time (s)");
ylabel("Amplitude");

usb = dsb1 - dsb2;

subplot(4,1,4);
plot(t, usb);
title("SSB-SC Upper Sideband (USB)");
xlabel("Time (s)");
ylabel("Amplitude");
</pre>
# TABULATION 
<img width="1499" height="875" alt="image" src="https://github.com/user-attachments/assets/7cfef369-eec1-4369-a741-93b88964cbcc" />

# CALCULATION 
<img width="1132" height="1599" alt="image" src="https://github.com/user-attachments/assets/fcb39d31-65fd-4375-bcbb-1ad360b40cbe" />
<img width="1244" height="1599" alt="image" src="https://github.com/user-attachments/assets/5beb9f46-ddc3-4c54-955d-f717f95a350b" />

# MODEL GRAPH 
<img width="1486" height="942" alt="image" src="https://github.com/user-attachments/assets/f429cbd4-87c3-4d16-9c0f-d67c3cc725f6" />

# RESULT
<img width="1280" height="615" alt="image" src="https://github.com/user-attachments/assets/adf699ec-c730-4ac1-8abd-106fed73fc17" />

<img width="1525" height="468" alt="image" src="https://github.com/user-attachments/assets/b6ade3df-70a8-4533-b444-a26d4e94bed7" />
