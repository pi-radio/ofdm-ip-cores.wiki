# Project status as of 23/02/2023
## FPGA Firmware
* **OFDM Framer**: The core functions properly*. Supporting modulations BPSK, QPSK, QAM16, QAM64,QAM256. Properly tested only BPSK.
* **IFFT**: After the latest refactoring core seems to work properly*.
* **FFT** : Core functions properly*.
* **Correlator** : Core also refactored recently and working properly*.
* **Synchronizer** : Core refactored recently and working properly*.
* **Pilot/Zero Subcarrier remover** : Core seems to work ok but will be eventually replaced by Jared's equalizer.
* **Demodulator** : Core working properly*. At the time supports BPSK, QPSK, QAM16 but only fully tested for BPSK and partially for QPSK.
* **Energy Estimator** : The core that calculates the magnitude squared of the time samples at the receiver. Working properly*.

*Until proven otherwise

## Driver

The driver is working for plain TX/RX scenarios, no buffering/retransmissions or CSMA. Shutdown and bring-up of interfaces is working properly.

## Digital loopback project

The digital loopback design works for pings/iperfs between the interfaces. Tested both UDP and TCP iperf. A couple of issues have appeared: 
1. Not adequately randomized data in the transmitted buffer can lead to malformed OFDM symbols because of intermodulations. Padding bytes added in the driver are random but nothing can be done at this point for user data.
2. Observed a stall in the RX DMA engine(deassertion of tready signal) of one of the interfaces when performing a TCP iperf test. After increasing the number of available scatter-gather descriptors and removing debug messages in the driver the issue seemed to disappear. The TCP iperf of the digital loopback utilizes almost 100% of the CPU so this could be also a possible cause for the stall.

## RFDC loopback project

Initial tests have been performed and received signals have been observed and synchronized at the receiver but unable to decode them because of phase offsets. Will test more thoroughly after integration of equalizer

# Next steps

* **Arbitrary packet lengths** : As of now only packet lengths below the transfer size of the DMA buffer can be served by the driver. This means no fragmentation can take place also. Extending the driver to support arbitrary lengths will require extra processing and state keeping.
* **Retransmissions**: Implemenation varies from protocol to protocol. Need to decide on the specifics.
* **CSMA/CA** : Implementation details can also vary. Need to decide on the specifics
* **High order modulations** : Until now only BPSK has been fully tested on the whole design. The code base for the rest of the modulations exist but needs to be tested. Also the demodulation process for QAM16 and above needs to be decided.
* **Coding/Whitening** : There is a need to randomize the bits in the transmitted buffer. This could be done with a whitening algorithm, or through coding algorithms(Solves first issue of the digital loopback design)
* **RX monitor** : This core will be the barrier between the receive chain of the FPGA and the PS. It will be placed just before the RX DMA engine, and withe the help of a FIFO, will monitor whether the PS has stalled, and therefore the DMA is not accepting any more data. In that case it will drop any demodulated packets until the DMA tready asserts again. This way, we manage to never put backpressure to the receive chain, maintain the packet boundaries as they're sent to the DMA, and we can also provide a way to signal to the PS the occurrence of overflows (Solves the second issue of the digital loopback design). 
* **Higher clock rate** : As of now the design has been tested with a 100 MHz clock. Running the design to a faster clock will also require more testing.