# sLang Wiki

## Overview

sLang is a domain-specific language (DSL) designed to facilitate the conversion of code into GeoJSON format. This GeoJSON can then be displayed on various mapping platforms. The purpose of sLang is to provide an intuitive and efficient way to represent geographic data programmatically.

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Syntax Guide](#syntax-guide)
- [Examples](#examples)
- [Converting to GeoJSON](#converting-to-geojson)
- [Displaying on a Map](#displaying-on-a-map)
- [Contributing](#contributing)
- [License](#license)

## Introduction

sLang is designed to make geographic data representation easier and more accessible. By writing code in sLang, users can create complex geographic shapes and features, which can then be converted into GeoJSON, a widely-used format for encoding a variety of geographic data structures.

## Getting Started

To begin using sLang, you'll need to set up your environment and familiarize yourself with the basic syntax and structure of the language.

### Prerequisites

- Install the sLang Kotlin parser (link to installation guide)
- Basic understanding of geographic data and GeoJSON format

### Installation

Follow these steps to install the sLang Kotlin parser:

1. Clone the repository:
    ```sh
    git clone https://github.com/yourusername/slang.git
    ```
2. Navigate to the project directory:
    ```sh
    cd slang
    ```
3. Build the Kotlin parser:
    ```sh
    ./gradlew build
    ```

## Syntax Guide

### Basic Structure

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

## Converting to GeoJSON

Once you have written your sLang code, you can convert it to GeoJSON using the sLang Kotlin parser. Here's how:

1. Save your sLang code to a file, e.g., `map.txt`.
2. Run the sLang Kotlin parser:
    ```sh
    java -jar slang-parser.jar map.txt map.json
    ```

This command will convert your sLang code into a JSON file named `map.json`.

## Displaying on a Map

To display your GeoJSON data on a map, you can use various mapping libraries such as Leaflet or Mapbox. Here is a basic example using Leaflet:

1. Include Leaflet in your HTML:
    ```html
    <link rel="stylesheet" href="https://unpkg.com/leaflet/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>
    ```

2. Create a map and add your GeoJSON data:
    ```html
    <div id="map" style="height: 500px;"></div>
    <script>
        var map = L.map('map').setView([51.505, -0.09], 13);

        L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
            attribution: '© OpenStreetMap contributors'
        }).addTo(map);

        fetch('map.json')
            .then(response => response.json())
            .then(data => {
                L.geoJSON(data).addTo(map);
            });
    </script>
    ```

## Contributing

We welcome contributions to sLang! Whether you want to add new features, fix bugs, or improve documentation, your help is appreciated.

### How to Contribute

1. Fork the repository
2. Create a new branch (`git checkout -b feature-branch`)
3. Make your changes
4. Commit your changes (`git commit -am 'Add new feature'`)
5. Push to the branch (`git push origin feature-branch`)
6. Create a new Pull Request

## License

sLang is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.
