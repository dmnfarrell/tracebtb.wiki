# TracebTB Manual

This tool is designed for a specific purpose of integrating spatial, genetic and movement metadata for animals who have been infected with bovine TB in Ireland. It is primarily a proof of concept tool but is functional in practice with real world data.

## Basic Usage

This is a graphical tool centred around a map display. The map is updated dynamically when new samples are selected. This map has a certain amount of interactivity. You can zoom in and out and pan with the tools at the bottom.

## Application layout

[[https://github.com/dmnfarrell/tracebtb/blob/c955ed9a70e597f22acc0d710e67543b866bb21a/img/scr1.png]]

The layout consists of the map display in the middle with docked widgets such as the various tables on the edges. The docks have blue title bars and can be moved around to attach at left, right or even top and bottom. They can also be detached as separate windows. The docks can be hidden and then re-enabled from the dock menu.

To the left of the map are the controls, which are always shown. The function of most are fairly self explanatory. The buttons have tooltips also.

## Adding your data

Here are the primary kinds of data used in this tool:

* You need at least some meta data and associated spatial data. 
* Genetic distances for samples to be clustered.
* Movement data can also be optionally added.
* LPIS data with herd land parcels (a shapefile). This is needed if you want to derive the spatial locations inside the application. Usually it's loaded once (as the file is large) to do this.

The first three can all be provided as text files with some specific requirements for data field names so we can merge and link the original samples. These data can be added from the File menu. 

### Meta data format

This is a table of sample names, herd number and animal ID. 

```
sample,Animal_ID,HERD_NO
A1,IE23213,R673277
A2,IE18536,R644276
B1,IE21733,R783233
B2,IE53243,R675221
...
```

### Genetic distances

These can be provided as a fasta sequence alignment of SNP positions derived from a variant calling tool like SNiPgenie.

### Movement data format

Movement data can be provided as a table with the following format:

```
id,tag,move_to,move_date,dob,sex,breed,data_type,event_type
IE23213,A567,2009-10-16,2017-03-27,F,CHX,FACT,
IE18536,X1270360,2009-05-21,2017-03-27,F,CHX,Mart,
IE18536,B1340701,2007-10-28,2017-03-27,F,CHX,Mart,
IE18536,B1450412,2007-03-27,2017-03-27,F,CHX,Birth
```

## Calculate SNP clusters

TBF

## Extract LPIS data for your samples

To get the centroid locations and parcels of farms in our table we can load the LPIS 'master' file. This contains the coordinates of all Irish herds. Do this by selecting tools->load LPIS file. This will take a moment to load. Then choose tools->extract LPIS data. This will find the spatial locations for your samples. 


