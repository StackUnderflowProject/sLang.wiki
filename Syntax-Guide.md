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

# Example

Below is an example of a all the structures and commands being used.

```sLang
city "Maribor" {
    stadium "Ljudski vrt" "Maribor" 11671 {
        rect((46.562276, 15.639868),
            (46.56318, 15.64029),
            (46.56298, 15.64114),
            (46.56207, 15.64076))
    }
    arena "Sportna Dvorana Lukna" "Atletski klub" {
        rect((46.56259, 15.63880),
        (46.562475, 15.639344),
        (46.563156, 15.639683),
        (46.563234, 15.639119))
    }
    road "Path" {
        var x1 = 46.558888
        var y1 = 15.6380435
        circle((x1, y1), 2)

        var x2 = 46.5591576
        var y2 = 15.6379105
        var angle = 120
        bend((x1, y1),(x2, y2), angle)

        var x3 = 46.561022
        var y3 = 15.6385397
        line((x2, y2),(x3, y3))

        var x4 = 46.561907
        var y4 = 15.6388807
        line((x3, y3), (x4, y4))

        var walk = 0
        if(walk) {
            var x5 = 46.562343
            var y5 = 15.639069
            line((x4, y4), (x5, y5))

            var x6 = 46.562013
            var y6 = 15.639711
            bend((x5, y5), (x6, y6), 110)

            circle((x6, y6), 2)
        } else {
            var x5 = 46.561124
            var y5 = 15.6423487
            line((x4, y4), (x5, y5))

            var x6 = 46.5630426
            var y6 = 15.6431915
            line((x5, y5), (x6, y6))

            var x7 = 46.563336
            var y7 = 15.642152
            line((x6, y6), (x7, y7))

            var x8 = 46.56319
            var y8 = 15.64198
            bend((x7, y7), (x8, y8), 90)

            circle((x8, y8), 2)
        }
    }
    building "Naselje" {
        var a = 46.561188
        var b = 15.6388432
        for(var j = 0, 1) {
            for(var i = 0, 4) {
                box(
                (a - i * 0.0001 + j * 0.00025, b + i * 0.0005 + j * 0.0002),
                (a + 0.0002 - i * 0.0001 + j * 0.00025, b + 0.0003 + i * 0.0005 + j * 0.0002))
            }
        }
    }
}
```

And snippet of the generated GeoJSON output
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "name": "Ljudski vrt",
        "club": "Maribor",
        "capacity": 11671
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              15.639868,
              46.562276
            ],
            [
              15.64029,
              46.56318
            ],
            [
              15.64114,
              46.56298
            ],
            [
              15.64076,
              46.56207
            ],
            [
              15.639868,
              46.562276
            ]
          ]
        ]
      }
    }, ...
```

Here is the output visualized on [geojson.io](https://geojson.io/)

![image](https://github.com/StackUnderflowProject/sLang/assets/67025603/978b2370-a2d0-4cff-b43b-d5268efecb90)

