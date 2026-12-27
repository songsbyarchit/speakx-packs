# What SpeakX listens with

The small SpeakX app fetches these two files once, the first time it opens. The full app carries them inside.

- `ear-1.z` is the phone recogniser [Allosaurus](https://github.com/xinjli/allosaurus) (model `uni2005`) by Xinjian Li and others, **GPL-3.0**. The weights are unchanged apart from being rounded to 8 bits, one scale per row, and zlib-packed. After unpacking: `EAR1`, then for each of the five two-way LSTM layers the input weights, the recurrent weights and the summed bias, forwards then backwards, then the output layer. Every row is a little-endian float scale followed by its signed bytes; every bias is little-endian floats.
- `more-*.bin` holds extra readings of the lines in the courses that ship inside the app. It is scrambled and of no use to anything else.
