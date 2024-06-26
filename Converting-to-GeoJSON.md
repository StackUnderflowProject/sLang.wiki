Once you have written your sLang code, you can convert it to GeoJSON using the sLang Kotlin parser. Here's how:

1. Save your sLang code to a file, e.g., `map.txt`.
2. Run the sLang Kotlin parser:

    ```sh
    ./gradlew run --args='map.txt map.json'
    ```

This command will convert your sLang code into a JSON file named `map.json`.
