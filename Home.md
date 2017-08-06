Welcome to the Fortuna-Linux wiki!

Fortuna Linux is an implementation of the Fortuna Cryptographically Secure Pseudo Random Number generator written specifically for Linux and to be utilized in the Cloud.

This implementation follows the spirit of the original Fortuna CSPRNG from Schneier and Ferguson from their book 'Cryptography Engineering': (https://www.amazon.com/Cryptography-Engineering-Principles-Practical-Applications/dp/0470474246/).

This implementation differs from the original algorithm in the following ways:

a) When a source generates n 'random' bytes of data, the original algorithm sends the n bytes to a single pool.  This implementation distributes the n bytes among the pools.

b) Each pool runs on its own thread, and the pool contents are protected by a mutex.  As the sources send bytes to each pool, the runtime determines which thread unlocks the pool mutexes, increasing the difficulty of an attacker to determine the ordering of the bytes within a given pool.

c) Each source also runs on its own thread.

d) Sources rely heavily on the rdtsc() 'read time stamp counter' to generate timing data that is difficult (impossible?) for an attacher to reproduce.  You can find a good description here: [rdtsc](https://en.wikipedia.org/wiki/Time_Stamp_Counter).  There are a lot of articles on the web about the need to be careful when using the rdtsc() instruction for performance timing.  However the exact reasons that make rdtsc() poor for timing make a good candidate for generating pseudo random numbers (good article here: [rdtsc](https://stackoverflow.com/questions/32570249/accuracy-of-rdtsc-for-benchmarking-and-time-stamp-counter-frequency) ).
