# RadioButtonDemo

A simple Java Swing application that uses five radio buttons to select a pet and display its image. When a radio button is selected, the application shows a message box with the selected pet name.

This repository also includes a browser version that uses HTML, CSS, and JavaScript.

## Files

- `RadioButtonDemo.java` - source code
- `index.html` - browser version
- `Images/` - image assets used by both demos
- `build.bat` - compile and run the Java app on Windows

## Run Java desktop version

1. Open a command prompt in `c:\RadioButtonDemmo`
2. Compile:
   ```
   javac RadioButtonDemo.java
   ```
3. Run:
   ```
   java RadioButtonDemo
   ```

Or run the one-click script:

```bat
build.bat
```

## Run browser version

1. Open `index.html` in your web browser.
2. If the images do not load, open the file from a simple local server or allow local file access in your browser.

### Open in browser (Windows)

- Double-click `index.html`
- Or open it from Edge/Chrome: `Ctrl+O` and select `index.html`

## Troubleshooting

If `javac` or `java` are not found, install the JDK and add it to your PATH.
