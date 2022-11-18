[Fast Multi-buffer IPsec Implementations on Intel® Architecture Processors](doc/fast-multi-buffer-ipsec-implementations-ia-processors-paper.pdf)
This paper describes the Intel® Multi-Buffer Crypto for IPsec Library, a
family of highly-optimized software implementations of the core
cryptographic processing for IPsec, which provides industry-leading
performance on a range of Intel® Processors.

[Processing Multiple Buffers in Parallel to Increase Performance on Intel® Architecture Processors](doc/communications-ia-multi-buffer-paper.pdf)

[Fast Cryptographic Computation on Intel® Architecture Processors Via Function Stitching](doc/communications-ia-cryptographic-paper.pdf)
Cryptographic applications often run more than one independent
algorithm such as encryption and authentication. This fact provides a
high level of parallelism which can be exploited by software and
converted into instruction level parallelism to improve overall
performance on modern super-scalar processors. We present fast and
efficient methods of computing such pairs of functions on IA processors
using a method called “function stitching”. 

[Intel® Carry-Less Multiplication Instruction and its Usage for Computing the GCM Mode](doc/clmul-wp-rev-2.02-2014-04-20.pdf)
This paper provides information on the instruction, and its usage
for computing the Galois Hash. It also provides code examples for
the usage of PCLMULQDQ, together with the Intel® AES New
Instructions for efficient implementation of AES in Galois Counter
Mode (AES-GCM).

[Enabling High Performance Galois-Counter Mode on Intel® Architecture Processors](doc/enabling-high-performance-gcm.pdf)
With the recent introduction of AES-NI instructions (including
PCLMULQDQ), highly-optimized implementations of GCM mode of
operation were made possible on Intel® Architecture Processors. In this
paper, we describe techniques to improve GCM performance further and
describe a few versions of optimized code with performance data.

[AES-GCM for Efficient Authenticated Encryption – Ending the Reign of HMAC-SHA-1?](doc/gueron.pdf)
Workshop on Real-World Cryptography Stanford University Jan. 9-11, 2013

[Optimized Galois-Counter Mode on Intel® Architecture Processors](doc/optimized-gcm-implementation.pdf)

[Software Optimizations for DES](https://link.springer.com/content/pdf/10.1007%2F978-3-319-77028-4_21.pdf)
This paper describes some software optimizations for the classical Data Encryption Standard (DES) cipher DES applicable for modern processor architectures that have SIMD instructions. Performance is gained by processing several messages in parallel, compared to processing single messages serially. An added value that the proposed optimizations offer is that the resulting implementations are also side channel protected, unlike other implementations that are found in open source libraries. For comparison, when measured on the latest Intel server processor (Architecture Codename Skylake), our side channel safe implementation is 3.2× faster than that of OpenSSL.

[Multi-buffer AVX-512 Accelerated Parallelization of CBCS Common Encryption Mode](https://networkbuilders.intel.com/solutionslibrary/multi-buffer-avx-512-accelerated-parallelization-of-cbcs-common-encryption-mode) Combining crypto enhancements on the latest Intel® Xeon® Processors with optimized software implementations can dramatically accelerate MPEG DRM encryption. This reduces the processing resource requirements of the “packager” and reduces the total cost of ownership for an over-the-top service.