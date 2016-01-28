Welcome to the WPF-SurfacePlot3D wiki!

# Project Goals

The primary goal of this project is to provide an **easy** way of generating **professional-looking** 3D surface plots within a WPF application. The three primary outputs of this project are intended to be:

1. A self-contained, self-regularted WPF UserControl object with bindable Properties, allowing 3D plots to be generated quickly and easily
2. A NuGet package that bundles the above functionality for easy installation
3. Documentation that provides easy-to-follow instructions for using the library

# Project Motivation

Generating 3D surface plots is not easy, and while there are several examples* of free, open-source 3D plotting routines, they all require a significant amount of work in order to add basic features such as axes labels. Other libraries** provide powerful 3D surface plotting capabilities, but only by piggybacking off of external services such as Gnuplot.

*Some examples of open-source WPF 3D surface plots snippets, as of early 2016:
- [High Performance WPF Chart tutorial](http://www.codeproject.com/Articles/42174/High-performance-WPF-D-Chart) - nice, high-performance 3D plots but lacking axes ticks and text/label functionality
- [This example from Helix Toolkit](http://helix-toolkit.org/demos/wpf/surfaceplot) - a great start (this project is based off Helix and this example in particular!), but without modifications the axes simply aren't readable
- [IronPlot for .NET](https://github.com/irriss/IronPlot.net) - probably very nice, but the documentation is lacking, hence not an easy or quick plotting solution

**Roundabout methods of generating 3D plots in WPF:
- [GnuplotCSharp](https://github.com/AwokeKnowing/GnuplotCSharp) - methods for calling Gnuplot within .NET applications; good for exporting plots for display via Gnuplot, but not great for displaying plots within the .NET application itself

Looking for 2D plots? Try these...
- [LiveCharts](https://github.com/beto-rodriguez/Live-Charts)
- [OxyPlot](http://oxyplot.org/)
- [An excellent 2D plotting tutorial for WPF](http://www.codeproject.com/Articles/1035375/How-to-Create-a-MVVM-Compatible-Line-Chart-Control)

# Roadmap Sketch
- Implementing Features and Improvements
  - Options for different data sources
    - Functions (i.e. f(x, y) with a defined (x, y) domain)
    - 2D array of points (using array indices as (x, y) domain)
    - 2D array of points, plus corresponding x- and y-arrays to give the domain
  - Colour/brush options
  - Colourbar
  - Boolean selectors for mesh visibility, grid visibility, axes appearance, etc.
  - Auto scaling based on input x, y, z ranges
  - Auto tick marks (can be overridden by the user)
  - User-defined scaling factors (in x, y, and z directions)
  - Gridlines appear as "backdrop" with conditional visibility
  - Axes labels and tick marks (with conditional visibility)
  - Write a WPF UserControl that implements all the features with appropriately-exposed properties
- Testing
  - Implement controls for showcasing different sample plots
  - Showcase different types of data sources
  - Showcase different types of colour schemes/brush options
- Sharing
  - Write documentation
  - Port some (or all) functionality back into the main Helix Toolkit? (discuss)
  - Blog post breakdown
  - Web page with documentation and screenshots


# Project Architecture

This project uses [Helix Toolkit](https://github.com/helix-toolkit/helix-toolkit) to display and manipulate 3D objects. Thus, the HelixToolkit.WPF library is a dependency of this project.

## Class Outline

There are three main classes:

1. SurfacePlotView - this class inherits from UserControl. It is the component that you can add directly to your XAML file. It exposes properties that can be used to control the appearance and behaviour of your 3D plot.
2. SurfacePlotViewModel - this class is intended to be used as a DataContext for the SurfacePlotView. To use the SurfacePlotView, you will add it to your XAML file, give it a name, and then in your code-behind you will create a new SurfacePlotViewModel and set it to be the DataContext of the SurfacePlotView. You can then call methods directly on the SurfacePlotViewModel in order to update it.
3. SurfacePlotVisual3D - this is the "underlying" model object which turns the input data into an appropriate set of 3D points, and which handles all the visualization information.

## Properties that the user may want control over

- GridType - None, OutlineCube, FullCube, Background
- GridStyle - line width, color, opacity
- XRange, YRange, ZRange - min, max 2-tuples for each axis
- XAxisLabel, YAxisLabel, ZAxisLabel
- AxesLabelStyle - font size, color, opacity
- XAxisTickInterval, YAxisTickInterval, ZAxisTickInterval
- AxesTickStyle - font size, color, opactiy
- ShowSurfaceMesh - bool ** OR ShowMesh = Both, X, Y, None
- SurfaceMeshStyle - line width, colour, opacity
- ShowGrid (the axes are part of the grid)
- ShowContourLines - i.e. points of equal elevation (also need to specify interval here?)
- SurfaceFaceColourStyle (= colour map ...? or just the style?)
- SurfaceBackColourStyle (material?)
- SurfaceBrush?

## Control Methods of the SurfacePlotViewModel

- Constructor: an overloaded function which will initialize a new plot, optionally based on the user's input data or input function
- **UpdateData()** - used to load a new set of data into the plot
- some appearance-focused functions? applying labels? TBD

## Internal Properties (not exposed)

(TBD)

# Misc. notes

- How to do unit testing? Need research
- Each property has defaults. The program will calculate/decide for you if the appropriate parameters are not passed in. [note: does the default-adjusting happen at the ViewModel or at the SurfacePlotVisual3D object itself?)
- INTERNAL vs. EXTERNAL use of the word "mesh" - in the case of externally-exposed properties, it's only used to decide whether to expose the "surface mesh." Internally, every model has to have a mesh, so the "Surface Mesh" could instead be called a "surfacegrid" to clarify the matter

References:

- https://msdn.microsoft.com/en-us/library/bb613553(v=vs.100).aspx
- https://msdn.microsoft.com/library/ms747437(v=vs.100).aspx
- http://stackoverflow.com/questions/25819543/helix-3d-toolkit-zoomextents-method-call-works-different-than-activating-zoome

To create a 3D model, our basic process is the following (this generalizes to all 3D objects!)
1. (Assume lights & camera & viewport are all going to be in place)
2. Define a mesh - in Helix, luckily we are able to create a RECTANGLE MESH instead of a triangle mesh.
3. Define TextureCoordinates on the mesh (based off colour map and surface brush)
4. START: define a meshbuilder (from Helix)
5. Add a rectangular mesh (points, texture coordinates)