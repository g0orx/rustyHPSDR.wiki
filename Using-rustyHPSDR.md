# Running the First Time
When rustyHPSDR is run for the first time it will create the wisdom file for FFTW3.  This can take a few minutes depending on the system it is running on.  Once created it will simply check the file and start the discovery process. Subsequently running rustyHPSDR will check the wisdom file has been created and go straight into the discovery process.

# Discovery
rustyHPSDR will try to discover any HPSDR compatible devices on all the network interfaces and then display a list of the discovered devices.


<img src="https://github.com/g0orx/rustyHPSDR/blob/main/images/discovery.png">