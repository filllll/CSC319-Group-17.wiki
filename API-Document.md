# API Documentation
## MapDataDrawer.java
### *constructor* MapDataDrawer(String filename, int rows, int cols)
- `filename` .dat file
- `rows` number of rows in .dat file
- `cols` number of cols in .dat file

Initialize MapDataDrawer with filename as .dat file containing rows and cols. It also read data from the file and store it in arrays, so it can be use later.
### `int` findMinValue()
Return the min value in the entire grid
### `int` findMaxValue()
Return the max value in the entire grid
### `int` indexOfMinInCol(int col)
- `col` selected col that want to search for minimum value

Return the index of minimum value in the specified column
### `void` drawMap(Graphics g)
- `g` Graphics object that already initialized and ready to be drawn

Draw the grid using the given Graphics object
### `int` drawLowestElevPath(Graphics g, int row)
- `g` Graphics object that already initialized and ready to be drawn
- `row` selected row that want to start drawing lowest elevation

Draw the lowest-elevation-change path of the given row and return the total change in elevation
### `int` indexOfLowestElevPath(Graphics g)
- `g` Graphics object that already initialized and ready to be drawn

Return the index of the starting row for the lowest-elevation-change path in the entire grid