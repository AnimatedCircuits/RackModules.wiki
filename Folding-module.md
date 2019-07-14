| Folding | Wavefolder module |
|---|:---|
|![](https://github.com/AnimatedCircuits/RackModules/blob/master/doc/Foldingv1_big.png?raw=true)|This module transforms the input signal according to a wave folding algorithm: the amplitude of the input signal is increased so that when it is above a threshold, the amplitude is reduced to put it below the threshold again. The reduction shape defines different ways of reducing the amplitude.|


## Folding shape
The wavefolding model can be chosen between **`triangular`** and **`sinusoidal`** ones, by clicking on the corresponding glyph.

## Folding depth
The *strength* of the wavefolding process is set with the **`Depth`** knob. 
By turning it CW, the input is signal is more amplified and so more of it is above the threshold and so is reduced, creating new harmonics.

The depth can be CV modulated thanks to the **`DEPTH`** CV input and the small black **`attenuator`** knob below the **`Depth`** knob.

You can tell Folding the polarity (bipolar : [-5V, 5V] or unipolar: [0V, 10V]) of the CV signal by clicking on the **`BI`** switch above the **`DEPTH`** label.

## Folding asymmetry
Asymmetry can be introduced in the process with the **`Offset`** knob.

The offset can be CV modulated thanks to the **`OFFSET`** CV input and the small black **`attenuator`** knob below the **`Offset`** knob.

You can tell Folding the polarity (bipolar : [-5..5V] or unipolar: [0..10V]) of the CV signal by clicking on the **`BI`** switch above the **`OFFSET`** label.

## Input and Output signals
The **`IN`** port is assumed to be an audio or bipolar CV signal [-5..5V].

The  **`OUT`**  port outputs the folded signal, in the audio or bipolar CV range [-5..5V].