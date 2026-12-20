# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/a0dccbd1-a9a2-4b21-b127-35a489134a8a" />
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/df5a7471-ccf1-4604-931f-c93656b6a359" />

# OUTPUT GRAPH :
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/15c6b326-c24c-4ca0-814d-ded55569e0f1" />


# RESULT :
The FIR filter was designed using Hamming window .

