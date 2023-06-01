# Intel(R) Multi-Buffer Crypto for IPsec Library - Test Applications

## Contents
- Overview
- Test application names and location history

## Overview
The [test](https://github.com/intel/intel-ipsec-mb/tree/main/test) directory contains multiple applications for testing the Intel(R) Multi-Buffer Crypto for IPsec Library.
Applications perform various types of testing such as Known Answer Tests (KAT), API input validation, fuzz testing and more.
Test application usage is documented in their README files, and assume the library is installed.

Please see the test [README](https://github.com/intel/intel-ipsec-mb/tree/main/test#overview) for more information on building and running the test applications.

## Test application names and location history
| Version | Locations                                                                                                                                                                                                                     |
|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| > v1.3   | test/kat-app/imb-kat (formerly ipsec_MB_testapp)  <br>test/xvalid-app/imb-xvalid  <br>test/fuzz-app/imb-fuzz-api  <br>test/fuzz-app/imb-fuzz-direct-api  <br>test/acvp-app/imb-acvp  <br>test/wycheproof-app/imb-wycheproof   |
| v1.3     | test/ipsec_MB_testapp  <br>test/ipsec_xvalid_test  <br>test/job_api_fuzz_test  <br>test/acvp_app  <br>test/wycheproof/wycheproof                                                                                              |
| v1.2    | test/ipsec_MB_testapp  <br>test/ipsec_xvalid_test  <br>test/job_api_fuzz_test  <br>test/acvp_app                                                                                                                              |
| v1.1    | test/ipsec_MB_testapp  <br>test/ipsec_xvalid_test  <br>test/job_api_fuzz_test                                                                                                                                                 |
| v0.55   | test/ipsec_MB_testapp  <br>test/ipsec_xvalid_test                                                                                                                                                                             |
| v0.53   | LibTestApp/ipsec_MB_testapp  <br>LibTestApp/ipsec_xvalid_test                                                                                                                                                                 |
| < v0.53 | LibTestApp/ipsec_MB_testapp                                                                                                                                                                                                   |
