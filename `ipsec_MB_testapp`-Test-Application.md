# Linux
## Install the library
- Use standard OS installer to install "intel-ipsec-mb" (`apt`, `dnf` etc.)
- Alternatively, install the library from a tarball following the instructions from [README](https://github.com/intel/intel-ipsec-mb\#7-installation)
## Steps to compile the tool
- Versions > v0.54: `cd test` and `make`
- Versions <= v0.54: `cd LibTestApp` and `make`

`ipsec_MB_testapp` command should appear in the current folder
## Running the tool
Examples:
- On Intel® Xeon® E5 v4 processors without AVX512: `./ipsec_MB_testapp --no-avx512`
- On Intel® Atom® processors with SSE support only: `./ipsec_MB_testapp --no-avx512 --no-avx2 --no-avx`
- On any Intel® processor: `./ipsec_MB_testapp --auto-detect`

The tool exercises a number of cryptographic operations and prints overall test result "PASS" or "FAIL".
See `./ipsec_MB_testapp -h` for more information.
# Windows
## Install the library
- Install from source following the instructions from [README](https://github.com/intel/intel-ipsec-mb\#7-installation)
## Steps to compile the tool
- Versions > v0.54: `cd test` and `nmake /f win_x64.mak`
- Versions <= v0.54: `cd LibTestApp` and `nmake /f win_x64.mak`

`ipsec_MB_testapp.exe` should appear in the current folder
## Running the tool:
Examples:
- On Intel® Xeon® E5 v4 processors without AVX512: `ipsec_MB_testapp.exe --no-avx512`
- On Intel® Atom® processors with SSE support only: `ipsec_MB_testapp.exe --no-avx512 --no-avx2 --no-avx`
- On any Intel® processor: `ipsec_MB_testapp.exe --auto-detect`

The tool exercises a number of cryptographic operations and prints overall test result "PASS" or "FAIL".
See `ipsec_MB_testapp.exe -h` for more information.
