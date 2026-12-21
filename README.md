# Solar System Visualization

An interactive visualization of the Solar System built with **D3.js**, developed as a project for the **Data Visualization** course at FERIT.

The goal is an educational tool that lets users explore the characteristics of each planet and follow their orbits through animation. The visualization shows realistic distances, sizes and orbital speeds of the planets, and compares their attributes using bar charts.

## Features

- Animated planets orbiting the Sun
- Clickable planets with a pop-up showing detailed information
- Zoom and pan
- Start, stop and reset the animation
- Bar charts comparing planets and their moons
- Sorting moon data in ascending or descending order

## Data

Data about the planets and their moons is stored in JSON format and includes diameter, mass, distance from the Sun, orbital period and more.

## Implementation

D3.js is used to create SVG elements representing the Sun, the planets and their orbits. Planet movement is animated with JavaScript functions that update their positions in real time.

## Testing

Testing covered:
- Correct display of planets and their orbits
- Interactivity of clickable planets
- Orbit animation
- Zoom and pan functionality
- Planet information pop-ups
- Correct display of charts

## Project Structure

- `index.html` – main HTML file
- `style.css` – styles
- `planetGraphs.js` – planet charts
- `moonGraphs.js` – moon charts
- `data/planetsDatabase.json` – planet data
- `images/` – images of the planets and the Sun

## Technologies

- HTML, CSS, JavaScript
- D3.js
- SVG
- JSON

## Running Locally

1. Clone the repository or download the `VIZ PROJEKT` folder.
2. Open the folder in Visual Studio Code.
3. Right-click `index.html` and choose **Open with Live Server** (Live Server is required for the charts to load correctly).
