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