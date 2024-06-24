# Structures

sLang code cosists of various geographic structures such as buildings, roads, and stadiums, which must all be contained in one outer city structure with a mandatory name. Here is a basic example of each:

- **Stadium**: Represent a structure with a mandatory name and optional metadata including team name and capacity.
    ```slang
    city "City name" {
        stadium "Stadium name" "Team name" 1000 {

        }
    }
    ```


# Commands

sLang code consists of various geographic entities such as points, lines, and polygons. Here is a basic example of each:

- **Point**: Represents a single geographic coordinate.
    ```slang
    Point(40.7128, -74.0060)
    ```

- **Line**: Represents a series of connected points.
    ```slang
    Line((40.7128, -74.0060), (34.0522, -118.2437))
    ```

- **Polygon**: Represents a closed shape defined by a series of points.
    ```slang
    Polygon((40.7128, -74.0060), (34.0522, -118.2437), (41.8781, -87.6298))
    ```

## Examples

Here are some examples to illustrate how to write sLang code:

- **Defining a Point**
    ```slang
    Point(40.7128, -74.0060)
    ```

- **Defining a Line**
    ```slang
    Line((40.7128, -74.0060), (34.0522, -118.2437))
    ```

- **Defining a Polygon**
    ```slang
    Polygon((40.7128, -74.0060), (34.0522, -118.2437), (41.8781, -87.6298), (40.7128, -74.0060))
    ```