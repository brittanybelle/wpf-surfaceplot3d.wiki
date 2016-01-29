(under construction - this page lists all the "public" methods and properties exposed by the SurfacePlotViewModel. this is the first layer of contact and, ideally, the only that most users will interact with after downloading the package)

## Setting up the surface plot

For each surface plot:
- Add a ``SurfacePlotView`` in your XAML file.
- In the code-behind of the XAML file, create a new ``SurfacePlotViewModel`` instance, and set it to be the ``DataContext`` of the ``SurfacePlotView``
- Everything else, call the appropriate methods on your ``SurfacePlotViewModel`` object

## Methods Exposed by SurfacePlotViewModel.cs

- [constructor w/input parameters]
- ``PlotFunction(... [overloaded])``
- ``PlotDataArray(... [overloaded])``
- ``SetXAxes(... [overloaded])`` - eg. ``SetXAxes(double xMinimum, double xMaximum, int numberOfTicks)``
- ``SetYAxes(... [overloaded])`` - eg. ``SetYAxes(double[] yAxes)``
- ``SetZAxes(... [overloaded])`` - eg. ``SetZAxes(double zMinimum, double zMaximum, double tickInterval)``

You can also access public properties in this way, just for consistency (they are functionally equivalent, though)
- ``SetPlotTitle(string title)`` < > ``surfacePlotViewModel.Title``
- ``SetXAxisLabel(string label)`` < > ``surfacePlotViewModel.XAxisLabel``
- ``SetYAxisLabel(string label)`` < > ``surfacePlotViewModel.YAxisLabel``
- ``SetZAxisLabel(string label)`` < > ``surfacePlotViewModel.ZAxisLabel``
- ``SetLabels(string title, string xAxisLabel, string yAxisLabel, string zAxisLabel)``

## List of Public Properties - SurfacePlotViewModel.cs

- DataPoints (``Point3D[,]``) (**NOTE** - should restrict this to a 'Get' method only? ditto for the Axes arrays)
- XAxisTicks (``double[]``)
- YAxisTicks (``double[]``)
- ZAxisTicks (``double[]``)
- Title (``string``)
- XAxisLabel (``string``)
- YAxisLabel (``string``)
- ZAxisLabel (``string``)
- ShowSurfaceMesh (``bool``)
- ShowContourLines (``bool``)
- ShowMiniCoordinates (``bool``)
- ColorValues (what to do with these?)
- ColorCoding
- Lights (what to do with these?)
- SurfaceBrush (what to do?)
