# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/61c64a0c-5fb1-47ef-9145-a494812efe18" />
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/22b815b6-6166-4b34-8862-1e90e5ed5e4e" />

# OUTPUT GRAPH :
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/f669c899-1613-4905-844d-725bcca29338" />

# RESULT :
The FIR filter was designed using Hanning window.
