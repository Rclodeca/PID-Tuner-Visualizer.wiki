# PID-Tuner-Visualizer wiki

## Class Screen
> **class Screen(self, name, YaxisLabel)**

Example Usage:

```python
app = QtGui.QApplication(sys.argv)

window = Screen("My Graph", "Meters")
window.show()

sys.exit(app.exec_())
```
> \_\_init\_\_(self, name, YaxisLabel)
```
Starts GUI by calling initUI()

        Parameters:
            name: Title of plot
            YaxisLabel: The label to appear on the Y Axis
        Returns:
            N/A
```
> initUI(self):
```
Draws the Graph on PyQt window. Connects signals (PV, Error, SP) to their necessary methods.

        Parameters:
            N/A
        Returns:
            N/A
```
> addSetPoint(self, sp):
```
Updates the current Setpoint and draws it on the graph.

        Parameters:
            sp: The Setpoint as an int
        Returns:
            N/A
```
> addErrorToPlot(self, toPlot): 
```
Updates the graph with a new Error data point.

        Parameters:
            toPlot: The Error value to be added to the graph. Should be a float.
        Returns:
            N/A
```  
> addPVToPlot(self, toPlot):
```
Updates the graph with a new PV data point.

        Parameters:
            toPlot: The Error value to be added to the graph. Should be a float.
        Returns:
            N/A
```  
> stop(self):
```
Stops the PyQt event loop. (Does not close the window)

        Parameters:
            N/A
        Returns:
            N/A
```     