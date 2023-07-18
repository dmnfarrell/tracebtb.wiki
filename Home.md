# TracebTB Manual

This tool is designed for a specific purpose of integrating spatial, genetic and movement metadata for animals who have been infected with bovine TB in Ireland. It is primarily a proof of concept tool but is functional in practice with real world data.

## Basic Usage

This is a graphical tool centred around a map display. The map is updated dynamically when new samples are selected. This map has a certain amount of interactivity. You can zoom in and out and pan with the tools at the bottom.

## Application layout

[[https://github.com/dmnfarrell/tracebtb/blob/c955ed9a70e597f22acc0d710e67543b866bb21a/img/scr1.png]]

## Data formats

Three primary kinds of data are used in this tool. You need at least spatial and genetic distance data. They can all be provided as text files with a specific format.

### spatial and other meta data

This is a table of sample names with lat and long values for the spatial locations of each sample. Normally these are the locations of farm herds (centroids of land parcels) or sett locations. They could also be capture locations of wildlife.

```
sample,lat,lon,country
A1,54.1150448498352,-6.88253943775043,Ireland
A2,54.2118128119312,-6.847691705698,Ireland
B1,54.1822520792772,-7.09087486232739,Ireland
B2,54.184003143,-7.0817350411,Ireland
D1,54.411216388944,-7.00761048343717,Ireland
...
```

### genetic distances

These should be provided as a sequence alignment of snp positions derived from a variant calling tool like SNiPgenie.

### movement data

Movement data can be provided as a table with the following format:

```
id,tag,move_to,move_date,dob,sex,breed,data_type,event_type
375212013430184,A567,2009-10-16,2017-03-27,F,CHX,FACT,
375212013430184,X1270360,2009-05-21,2017-03-27,F,CHX,Mart,
375212013430184,B1340701,2007-10-28,2017-03-27,F,CHX,Mart,
375212013430184,B1450412,2007-03-27,2017-03-27,F,CHX,Birth
372212031591017,A770,2010-10-28,2018-02-03,M,FR,FACT
```
