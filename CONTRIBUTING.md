# Contributing

Thank you for helping with the NextIoT libraries.

## Issues

Bugs and questions are welcome as issues in the library's repository. For a
bug, give the library version, the board and its board package (or ESP-IDF,
Python or MicroPython version), what you expected, what happened, and the
Serial or console output. The issue form asks for these.

## Pull requests

The libraries are developed together in the NextLabs repository, which keeps
the four of them on the same protocol, and each release is exported here. A
pull request is reviewed here as usual; once accepted it is applied there,
with you as its co-author, and arrives here with the next release.

Before you open one, run the checks the repository's CI runs:

| Repository | Checks |
|---|---|
| nextiot-arduino | `python3 extras/tests/run_native_tests.py`, then compile the examples with `arduino-cli compile --library . examples/<Example>` |
| nextiot-arduino-* modules | compile the examples with NextIoT Core next to the module |
| nextiot-esp-idf | `idf.py -C test_app build` and `idf.py -C nextiot/examples/<Example> build` |
| nextiot-python | `python -m unittest discover -s tests` |
| nextiot-micropython | `python -m unittest discover -s tests` (set `MICROPYTHON` to a unix-port binary to run it on MicroPython too) |

Keep to what the libraries promise: no library from anyone else, and the
same behaviour as the other libraries for the same protocol rule.

## License

By contributing you agree that your contribution is licensed under the MIT
license of the repository.
