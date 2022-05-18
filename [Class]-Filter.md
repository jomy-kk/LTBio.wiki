This class allows you to design digital filters! Conventional digital filters apply changes to the frequency domain of a sequence of samples. They can be very useful to cancel noise and artifacts that come along with the acquisition of your Biosignals.

### How to instantiate a Filter

Give the following design properties:

* `fresponse`: The frequency response of the filter. Choose one of these: 

  * `FIR` - Finite Impulse Response
  * `BUTTER` - IIR Butterworth
  * `CHEBY1` - IIR Chebyshev 1
  * `CHEBY2` - IIR Chebyshev 2
  * `ELLIP` - IIR Elliptic
  * `BESSEL` - IIR Bessel

* `band_type`: If frequency bands should be passed or rejected. one of these:

  * `LOWPASS` - Low-pass
  * `HIGHPASS` - High-pass
  * `BANDPASS` - Band-pass
  * `BANDSTOP` - Band-stop

* `cutoff`: If `LOWPASS` or `HIGHPASS` are chosen, give 1 frequency cutoff in Hz (in float). If `BANDPASS` or `BANDSTOP` are chosen, give 2 frequency cutoffs in Hz (in tuple of floats).

* `order`: The filter order (in int), i.e., the number of coefficients of its _H_ function. The more the better the result, but also the worst the computation time.

#### Example

```
filter = Filter(fresponse=FrequencyResponse.ELLIP, band_type=BandType.LOWPASS, cutoff=15, order=4)
```

### Getters and Setters