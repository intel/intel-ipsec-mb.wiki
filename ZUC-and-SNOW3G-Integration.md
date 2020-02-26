## ZUC, SNOW3G and KASUMI have been added to the library for release version 0.53

The three algorithms are supported in [DPDK](https://www.dpdk.org/) and since **DPDK 20.02** intel-ipsec-mb starts provide implementation for them vs previously used LIBSSO libraries.

intel-ipsec-mb also provides multiple algorithm implementations for GCM and AESNI DPDK polled mode drivers.

### Further development and maintenance of ZUC, SNOW3G and KASUMI implementation will only take place within intel-ipsec-mb library.

***

**Q:** What if I use DPDK 19.11? Can I use intel-ipsec-mb to provide SNOW3G and ZUC?

**A:** Yes, DPDK 19.11 ZUC and SNOW3G polled mode drivers can be patched to use intel-ipsec-mb.

***

**Q:** What if I use DPDK 18.11? Can I use intel-ipsec-mb to provide SNOW3G and ZUC?

**A:** We are currently analyzing this case. Please contact us if there is a need for such support.

