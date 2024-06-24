# Structures

sLang code consists of various geographic structures such as buildings, roads, and stadiums, which must all be contained in one outer city structure with a mandatory name. Here is a basic example of each:

- **Stadium**: Represent a stadium structure with a mandatory name and optional metadata including team name and capacity.

    ```slang
    city "City name" {
        stadium "Stadium name" "Team name" 1000 {
        }
    }
    ```

- **Arena**: Represent an arena structure with a mandatory name and optional metadata including team name and capacity.

    ```slang
    city "City name" {
        arena "Arena name" "Team name" 1000 {
        }
    }
    ```

- **Building**: Represent a building structure with a mandatory name.

    ```slang
    city "City name" {
        building "Building name" {
        }
    }
    ```

- **Road**: Represent a road structure with a mandatory name.

    ```slang
    city "City name" {
        road "Road name" {
        }
    }
    ```


# Commands

sLang code consists of various geographic entities such as lines, curves, circles and polygons. Commands can only be inside defined structures and define the shape of the given structure. Here is a basic example of each:


- **Line**: Represents a series of connected points, given two points.
    ```slang
    city "City name" {
        road "Road name" {
           line((40.7128, -74.0060), (34.0522, -118.2437))
        }
    }
    ```

- **Bend**: Represents a series of connected points that form a curved line, given two points and an angle.
    ```slang
    city "City name" {
        road "Road name" {
           bend((40.7128, -74.0060), (34.0522, -118.2437), 90)
        }
    }
    ```

- **Box**: Represents a series of connected points that form a rectangle, given two points.
    ```slang
    city "City name" {
        road "Road name" {
           box((40.7128, -74.0060), (34.0522, -118.2437))
        }
    }
    ```

- **Rect**: Represents a series of connected points that form a polygon, given four points.
    ```slang
    city "City name" {
        road "Road name" {
           rect((40.7128, -74.0060), (41.7128, -74.0060), (41.7128, -72.0060), (40.7128, -72.0060))
        }
    }
    ```

- **Circle**: Represents a series of connected points that form a curved line, given two points and an angle.
    ```slang
    city "City name" {
        road "Road name" {
           bend((40.7128, -74.0060), (34.0522, -118.2437), 90)
        }
    }
    ```

- **Defining a variable**: Variables can contain a real number value
    ```slang
    var x = 3.14
    ```

- **For loop**: Loops are a useful tool in any language
    ```slang
    for (var i = 0, 10) { }
    ```

- **If**: Conditionals compare two real number values and return a true-false value
    ```slang
    if (x > 2) { 
        // do something
    } else {
        // do something else
    }
    ```