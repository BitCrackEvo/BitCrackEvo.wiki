# Understand how BitCrackEvo works

You need to know [elliptic curve cryptography](https://andrea.corbellini.name/2015/05/17/elliptic-curve-cryptography-a-gentle-introduction/) to understand this page.

## Memory

The most important is to understand GPU usage.

### CPU

At startup, the original program need the private key in host memory.

BitCrackEvo do not need private key in host memory because it's generate by the GPU.

### GPU

At startup, the original program need X coordonnate, Y coordonnate, temp Chain value and the private keys in device memory. Then only X coordonnate, Y coordonnate and temp Chain value are need. 1/4 of memory space is lost.

BitCrackEvo do not need private key. It need only X coordonnate, Y coordonnate and temp Chain value and the private keys in device memory at startup. Then only X coordonnate, Y coordonnate and temp Chain value are need. Memory usage are inscrise of 25 %.


