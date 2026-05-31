# Signal Class for MATLAB
A value class combining a vector with samples, associated sample rate, and an
optional description. May be useful for models with frequent sample rate
changes that become hard to keep track of, or generally complex models
involving arrays of signals. The class overloads most common arithmetic
operations.

# Content 
## Main properties
- `samples` - a row-vector with samples.
- `Fs` - sample rate in Hz.
- `description` - optional description disregarded in comparisons.

## Dependent properties
- `n` - number of samples.
- `Ts` - sample period in seconds.
- `t` - time vector from 0 s.
- `re` - alias for a vector with the real part of each sample.
- `im` - alias for a vector with the imaginary part of each sample.
- `Abs` - alias for a vector with the absolute value of each sample.
- `Angle` - alias for a vector with the angle of each sample.

## Overloaded arithmetic operators
The class provides implementations for `+`, `-`, `.*`, `.\`, `./`, `.^`, `~=`,
`==`, and `'`. All binary operations support the singleton dimension expansion.

## Overloaded MATLAB functions
The class implements `abs()`, `angle()`, `sum()`, `rms()`, `isreal()`,
`upsample()`, and `downsample()`. The functions behave identically to the
built-in ones. In addition, the class has an implementation of `bsxfun()`
behaving the same as the built-in function, but with slightly different syntax.

## Custom signal processing methods
- `apply` - apply a function to the signal.
- `filter_without_transient` - apply a FIR filter to the signal minimizing the
caused transient effects.
- `clip` - clip samples to the specified boundries.
- `split_re_im` - create separate signals from the real and imaginary parts.

## Miscellaneous methods
- `plot` - plot samples processed by a function.
- `from_struct` - create a Signal object from a structure.
- `to_struct` - convert a Signal object to a structure.

# Dependencies
The code is tested in MATLAB R2025b, but should work in some older versions as well.

[![View Signal-Class-for-Matlab on File Exchange](https://www.mathworks.com/matlabcentral/images/matlab-file-exchange.svg)](https://se.mathworks.com/matlabcentral/fileexchange/182624-signal-class-for-matlab)
