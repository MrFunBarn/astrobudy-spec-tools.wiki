# Interactive Normalization  

The interface is a simple plot of the original data, with the fit over-plotted and a preview of the normalized data. The points chosen to represent the continuum level are also shown.
 
![Basic-Matplotlib-Window] (https://github.com/MrFunBarn/chiron-spec-tools/blob/master/images/Sample-matplotlib-window.png)

Interactive norm is a modal editor (not unlike vim or emacs). the above images shows a sample in the edit-fit-points mode. During Interactive normalization, you can build an initial fit, edit a previously determined fit, trim bad portions of the spectra, and navigate between all the orders/bands. The orders can be fit in any order that you choose and you can leave as many orders unfit as you desire. Your progress is saved every time you make/change a fit, trim the data or edit the trim region, and anytime to move to another order. You can quit normalization and pick-up where you left off at any time and if something happens while your normalizing the data, the frequent saves prevent you from loosing your work.

## The Matplotlib Window  

## Key Bindings  

The Key bindings are case-sensitive ( I know that sucks but there are only so many keys on a Key board)
- T - Enters trim mode from pick points/browse mode or enter delete trim section if your in edit fit mode.
- C - Capital C to clear all the fit points and trim regions for the current order.
- q - Leave trim or edit fit mode and return to navigation mode.
- Q - Leave interactive normalization. 
- l - Fit a cubic spline to the selected points.
- e - Edit a previously determined fit.
- up arrow, right arrow - (browse modes) Move to the next order up.
- down arrow, left arrow - (browse modes) Move to the next order down.
- up arrow, down arrow - (editing modes) Move up/down by 5%.
- left/right arrow - (edit fit mode) Move point left/right one pixel.
- u - (editing modes only) move up by 0.5%. This is a smaller step than an arrow key movement.
- n - (editing modes only) move down by 0.5%. This is a smaller step than an arrow key movement. 
- w - Save you progress(not usually need as interactive norm auto-saves at critical junctures).
- m - Display the data smoothed the with a 3px box car (doesn't affect the actual data).
- M -Turn off Smooth display for the current order.
- A - (edit fit mode) Add a point to the fit at the location of the mouse when A is pressed.
- D - (edit fit mode) Delete the currently selected point from the fit.
- r - show a fitting guide if supplied.
- R - adjust the scaling of fighting guide.  
- Ctrl - (edit fit mode) move one fit point right.
- Alt - (edit fit mode) move one fit point left. 


## Modes  

#### Pick Points/Browse
This is the mode that your in when starting a new normalization or if you've cleared all the fit data. Clicking in the plot window will add a fit point at the location of the  mouse click.
#### Fitted/Browse (l)
This is the mode your in once you've defined fit points and fit those points (l). 
#### Editing Fit (e)
This mode can only be accessed once a fit has been calculated for the current order/band. Once in this mode you can select fit points and move the points to adjust the fit.
#### Trimming (T)
Can only be accessed from Pick Points/Brows mode. Here you can define a trim region by clicking on left and right bounds of the region that you want to trim. Once a trim region is defined, your put back into Pick Points/Browse mode. If you want to define another trim region you just enter trim mode again and select another region.
#### Editing Fit Points -> Del-Trim (T)
Can only be accessed from editing fit mode. You can click on a trim region and the trim region is deleted (i.e. the data in the region is restored.
## Typical Work Flow  


1. Open the spectra to normalize.
2. You will be in Pick Points/Browse mode. Navigate to the order you wish to start normalizing and start finding a fit by clicking where you want fit points to be located.
3. Once you have selected points create the actual fit by hitting l. The mode will now be Fitted/Browse.
4. If you want to edit any of the fit point locations, hit e to enter edit fit points. Once your happy with the fit, press q to return to Fitted/Browse.
5. Once all orders are normalized, press Q to save and quit.

## Trouble Shooting  

If your struggling to get a fit point to move where you want it to while editing a fit, a solution may be to delete the point and add a new one back in where you wanted the original point to go.