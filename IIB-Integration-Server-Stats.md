## # Note this is for IIB 10.0.0.7 and above, to make an execution group/integration server logs stats to a CSV.

`
#for windows you need to put in the extra \ at the end else it wont log to that folder it logs to the higher folder with that prefix
mqsichangeproperties IIB_1  -e default -o ComIbmStatsFileWriter -n filePath  -v C:\IIB_Stats\
mqsichangeproperties IIB_1  -e default -o ComIbmStatsFileWriter -n numberOfFiles -v 3
mqsichangeproperties IIB_1  -e default -o ComIbmStatsFileWriter -n sizeOfFile   -v 25

#turn it on 
mqsichangeflowstats IIB_1 -a -e default -j -c active -n basic  -o csv

#turn it off 
mqsichangeflowstats IIB_1 -a -e default -j -c inactive -n basic  -o csv

mqsireportproperties IIB_1  -e default -o ComIbmStatsFileWriter -r

mqsireportflowstats IIB_1 -s -a -e default -j
`