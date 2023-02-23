# Project status as of 23/02/2023
## FPGA Firmware
* **OFDM Framer**: The core functions properly*. Supporting modulations BPSK, QPSK, QAM16, QAM64,QAM256. Properly tested only BPSK.
* **IFFT**: After the latest refactoring core seems to work properly.
* **FFT** : Core functions properly
* **Correlator** : Core also refactored recently and working properly
* **Synchronizer** : Core refactored recently and working properly
* **Pilot/Zero Subcarrier remover** : Core seems to work ok but will be eventually replaced by Jared's equalizer.
* **Demodulator** : Core working properly. At the time supports BPSK, QPSK, QAM16 but only fully tested for BPSK and partially for QPSK.

## Driver

The driver is working for plain TX/RX scenarios, no buffering/retransmissions or CSMA. Shutdown and bring-up of interfaces is working properly.

## Digital loopback project

The digital loopback design works for pings/iperfs between the interfaces. Tested both UDP and TCP iperf. A couple of issues have appeared:
* Not adequately random data in the transmitted buffer can lead to malformed OFDM symbols because of intermodulations. Padding bytes added in the driver are random but nothing can be done at this point for user data.
* Observed a stall in the RX DMA engine(deassertion of tready signal) of one of the interfaces when performing a TCP iperf test. After increasing the number of available scatter-gather descriptors and removing debug messages in the driver the issue seemed to disappear. The TCP iperf of the digital loopback utilizes almost 100% of the CPU so this could be also a possible cause for the stall.

## RFDC loopback project

Initial tests have been performed and received signals have been observed and synchronized at the receiver but unable to decode them because of phase offsets. Will test more thoroughly after integration of equalizer

# Next steps

