# logfmt-blood: a port of the Python library logfmt in Blood

logfmt-blood is an independent port of part of the Python library [logfmt](https://github.com/jkakar/logfmt-python) 0.4 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: log lines of key=value pairs, read and written. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/formats.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`parse` and `format`, with the original's treatment of quotes, flags without a value and broken lines

**Limits:** `parse` reads a stream in blocks of 512 lines, so it does not suit following a log that is still being written. Lines must be text, not bytes. Numbers other than small integers and floats, and objects, are turned into text by Python. There is no `LogfmtFormatter`, which fails in the original too. The original collects each word in a tuple that it copies for every character, and part of the gain comes from not doing that.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/logfmt-blood.git
cd logfmt-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("logfmt")
```

## Tests

3 tests in Blood, and 643 cases with the same result as the original. The port refused 1 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Parse 1,000 request log lines | 35.8 | 1.6 | 22 times faster |
| Format 1,000 records | 4.51 | 0.78 | 5.8 times faster |
| Parse one line | 0.0351 | 0.00463 | 7.6 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can logfmt-blood replace the Python library logfmt?

Only for the part it covers: `parse` and `format`, with the original's treatment of quotes, flags without a value and broken lines. `parse` reads a stream in blocks of 512 lines, so it does not suit following a log that is still being written. Lines must be text, not bytes. Numbers other than small integers and floats, and objects, are turned into text by Python. There is no `LogfmtFormatter`, which fails in the original too. The original collects each word in a tuple that it copies for every character, and part of the gain comes from not doing that. For input it does not cover it stops with an error. You build it yourself, and importing logfmt still loads the original.

### Is logfmt-blood faster than logfmt?

In the main task (Parse 1,000 request log lines) this project measured 35.8 ms for the original and 1.6 ms for the Blood version, which is 22 times faster. No measured task was slower.

### Does logfmt-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
