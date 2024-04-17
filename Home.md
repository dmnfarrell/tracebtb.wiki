# TracebTB Manual

This tool is designed for a specific purpose of integrating spatial, genetic and movement metadata for animals who have been infected with bovine TB in Ireland. It is primarily a proof of concept tool but is functional in practice with real world data.

## Basic Usage

This is a graphical tool centred around a map display. The map is updated dynamically when new samples are selected. This map has a certain amount of interactivity. You can zoom in and out and pan with the tools at the bottom.

## Application layout

[[https://github.com/dmnfarrell/tracebtb/blob/c955ed9a70e597f22acc0d710e67543b866bb21a/img/scr1.png]]

The layout consists of the map display in the middle with docked widgets such as the various tables on the edges. The docks have blue title bars and can be moved around to attach at left, right or even top and bottom. They can also be detached as separate windows. The docks can be hidden and then re-enabled from the dock menu.

To the left of the map are the display controls, which are always shown. The buttons have tooltips that explain what most of them do. Most of the buttons are toggle switches that switch a display feature on and off, such as whether to show moves or land parcels. When these are pressed the map will update accordingly. When selections are changed the map also is updated.

## General usage

### Making selections

The basis of the application is to select an arbitrary set of samples which are then reflected in the plot. This is done by:

1. Selecting the group. This is samples grouped together by feature (any non-numeric column). 
2. Selecting rows from the table. Highlight the rows by dragging or using shift or ctrl click. Then right click and choose 'Select Samples' or 'Add to Selection'.

### Save a selection

Since it's awkward to remember what you selected last, you can save a selection for later. Go to the Selections menu->Save Selection. You will be asked for a label. This will be retained when you save your project.

### Finding a sample

You can search for one or more samples in the table by choosing the Filter button in the top toolbar. This will bring up a basic search bar at the bottom of the table. Enter any text matching all or part of the search target. You can restrict to a specific column and allow case sensitivity. Press the search button and the table will update with the rows found. You can then select the samples as normal from these rows if needed. To restore the full table close the search widget.

### Dock widgets

Some information, often tables, will be displayed as dock windows on the left or right of the map. The main table is also a docked window. Any of these can be closed at any time and re-opened via the Dock menu.

## Simulate test data

You can simulate the input files for testing this application using a simple agent based model. This is accessible from the toolbar. When it's opened you will see the interface below:

[[https://github.com/dmnfarrell/tracebtb/blob/eba1c88eea7df281f592bca223059e58521d3a7b/img/simulate_scr.png]]

There are several options, including the ability to simulate moves between farms. The model is run for a given number of steps and you will see the network updating as infection is spread. When finished you can select a folder to save to and click 'write results'. The results in this folder can then be loaded into tracebtb using File->Load Simulated Data. Note the locations of parcels can be overlayed on the interactive map but won't match real places obviously.

