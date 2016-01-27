Welcome to the WPF-SurfacePlot3D wiki!

# Initial Roadmap Sketch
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