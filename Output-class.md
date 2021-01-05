The output is based on dictionaries, and any custom friction or drainage classes should contain the function getDictionary() which returns the desired output variables from that class.

The file formats currently supported are:
* binary .mat (import scipy.io)
* human readable .json (import json)

The output is split in full output which is sufficient for model restart, and reduced output where all quantities are averaged over the glacier length.


default folder structure:
/src/ which contains a INIT file and the run script
/data/ which contains the full output split into time-steps
/date_reduced/ which contains the reduced output