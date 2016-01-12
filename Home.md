Welcome to the CodaNorm wiki!

CodaNorm is a software package for the body-wave attenuation calculation by the coda-normalization method.
The software package CodaNorm is an open source seismological software. It consists of two separate utilities: a converter baikal2gse allows the conversion of the seismic waveforms of the regional seismic station networks in Southern Siberia and Yakutia to the GSE2 format and the program CodaNorm is designed to estimate the seismic wave attenuation of local and regional earthquakes and explosions using the extended coda-normalization method for different frequency ranges.

The software package consists of the converter baikal2gse, the utility findEQ for the preparing of the input data file on the basis of a catalog of earthquakes and program CodaNorm for calculating the seismic quality factor.
To write software package an interpreted programming language Python was used. To link the different modules of the program the Obspy package [2] was used. Python framework for processing seismological data, which provides parsers for common file formats and different seismological signal processing routines in order to facilitate rapid application development for seismology.

Program CodaNorm. CodaNorm program allows to calculate the seismic quality factor using the coda-normalization method [1]. The calculation is made on the base of earthquake records obtained at the same seismic station. The program is implemented in the programming language Python (v. 2) and to run it libraries of numerical calculations Numpy (www.numpy.org), Scipy (www.scipy.org) and Python framework for processing seismological data (www.obspy.org) are required to be installed besides the standard libraries. The Matplotlib library is required to visualize the process of calculating (www.matplotlib.org). Installing the libraries and of all the necessary dependencies is possible using Python Setuptools (https://pypi.python.org/pypi/setuptools) and Obspy settings: the command easy_install obspy. 
The algorithm of the program CodaNorm: when you start the program, CodaNorm reads the configuration file coda.conf, its main parameter is the name of the input file with the separator of columns (by default, any consecutive whitespaces act as delimiter). This file contains the necessary input data: earthquake origin time, arrival times of P- and S-waves at seismic stations, those parameters (international code and coordinates) are also inputed into the configuration file. Also, the path to the directory with the waveforms is specified in the input file.
The values of lapse time windows for P-, S-wave and coda (in seconds) and the coefficient for calculating of the beginning of coda (coef) are specified in the configuration file. The coef-value is usually taken to be equal to 2 which corresponds to twice the S-wave travel time [3]. In addition, the configuration file has a debug option of drawing graphs with drawing marks of seismic wave arrivals on the origin/filtered seismogram. The central frequencies are directly specified as a string of integers, eg ‘1 2 4 6 8’, separated by space or tabs, where the numbers determine the central frequencies with respect to which the lower and upper limits of the frequency domain are calculated.
The program has a choice between obtaining of normalized values of the original amplitudes of the seismogram or values of amplitude spectrum, which is also defined in the configuration file (please, see Listing 1 for example).
Listing 1. Example of configuration file:
[main]
# Any line begins with # is ignored
input_file = inputSTATION.dat
# Station code
station = STATION
# coords
station_lat = 55.45
station_lon = 37.36
# window size of P-, S-, coda-wave (in seconds)
sd = 8
# coefficient (* time of S)
coef = 2.5
# draw 
plot = True
# Frequencies
freqs = 0.5 1 3 9 12
# algorithm (SQRT_SUM_SPECTRUM_AMP or NORMALIZE)
algorithm = SQRT_SUM_SPECTRUM_AMP
