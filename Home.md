Welcome to the 4-Punkt-Messung-mit-Keithley-2700-und-7700-Modul wiki!



# The 4-point measurement program is designed to: 

* Measure boards with resistors and temperature sensors 
* Calculate the resistance-temperature coefficient
* Conduct error analysis

For this purpose, the boards can consist of either one resistor and one temperature sensor, or several resistors and a temperature sensor.

All resistors are measured using a 4-point probe. The program can convert PT100, PT500, and PT1000 resistors into temperature values (in °C).

Each resistor measurement is saved into a CSV data file and can be loaded later for further analysis.


The program was written for a Keithley 2700 with a 7700 module.



# To run the code you need to install

* serial (pip install pyserial) 
* matplotslib (pip install matplotlib) 
* pandas (pip install pandas) 
* openpyxl (pip install openpyxl)

