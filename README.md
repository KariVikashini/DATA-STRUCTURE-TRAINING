# Machine Monitor Dashboard

A complete, single-file web application for real-time Industrial IoT monitoring with a modern, responsive design.

## Features

### 🖥️ UI/UX Design
- **Responsive Layout**: Modern design with header and vertical sidebar
- **Dynamic Navigation**: Three machine buttons (3D Printer, CNC Mill, Air Compressor)
- **Real-time Updates**: Content updates without page reload
- **Color-coded Status**: Green (Normal), Amber (Warning), Red (Critical)

### ⚙️ Functional Requirements
- **Rule Engine**: Safety thresholds applied to all machines
- **Real-time Data**: Simulated SQL database with live data generation
- **Historical Charts**: 60-minute rolling trend with sensor filtering
- **Status Monitoring**: Current status refresh every 30 seconds

### 🔧 Technical Implementation
- **Single File**: Complete HTML application with embedded CSS/JavaScript
- **Tailwind CSS**: Professional, modern styling
- **Chart.js**: Interactive historical data visualization
- **Responsive Design**: Works on desktop, tablet, and mobile

## Safety Thresholds

| Sensor Type | Normal (Green) | Warning (Amber) | Critical (Red) |
|-------------|----------------|-----------------|----------------|
| Temperature | 20-70°C        | 70-85°C         | >85°C          |
| Vibration   | 0-5 mm/s       | 5-10 mm/s       | >10 mm/s       |
| Current     | 0-10 A         | 10-15 A         | >15 A          |

## Quick Start

### Method 1: Direct Browser Opening
1. Download the `machine-monitor-dashboard.html` file
2. Double-click the file to open it in your default web browser
3. The dashboard will load immediately with simulated data

### Method 2: Local Web Server (Recommended)
1. Download the `machine-monitor-dashboard.html` file
2. Open a terminal/command prompt in the file directory
3. Start a local web server:

   **Python 3:**
   ```bash
   python -m http.server 8000
   ```

   **Python 2:**
   ```bash
   python -m SimpleHTTPServer 8000
   ```

   **Node.js (if installed):**
   ```bash
   npx http-server
   ```

4. Open your browser and navigate to:
   ```
   http://localhost:8000/machine-monitor-dashboard.html
   ```

## Usage Guide

### 1. Machine Selection
- Click on any machine button in the left sidebar:
  - 🖨️ **3D Printer**
  - ⚙️ **CNC Mill** 
  - 🔧 **Air Compressor**
- The main content area updates dynamically to show the selected machine's data

### 2. Current Status Monitoring
- **Status Indicator**: Color-coded circle showing overall machine health
- **Current Status Button**: Click to manually refresh current data
- **Auto-refresh**: Status updates automatically every 30 seconds
- **Last Updated**: Timestamp showing when data was last refreshed

### 3. Historical Data Chart
- **Time Range**: Shows 60 minutes of rolling historical data
- **Sensor Filtering**: Use dropdown to filter by:
  - All Sensors (default)
  - Temperature only
  - Vibration only
  - Current only
- **Interactive**: Hover over data points for detailed values
- **Real-time**: Updates automatically with new data

### 4. Sensor Analysis Panel
- **Individual Sensor Status**: Each sensor shows current value and status
- **Color-coded Cards**: Background color matches sensor status
- **Safety Thresholds**: Reference panel showing all threshold values

## Data Simulation

The application includes a sophisticated data simulation system:

### Database Structure
```javascript
{
    timestamp: Date,      // When the reading was taken
    machine_id: String,   // '3d-printer', 'cnc-mill', 'air-compressor'
    sensor_type: String,  // 'temperature', 'vibration', 'current'
    sensor_value: Number  // Sensor reading value
}
```

### Machine Characteristics
- **3D Printer**: Baseline sensor values (moderate temperature/vibration)
- **CNC Mill**: Higher baseline values (runs hotter, more vibration)
- **Air Compressor**: Medium baseline values with periodic spikes

### Data Generation
- **Initial Data**: 60 minutes of historical data generated on startup
- **Live Updates**: New data points every 5 seconds
- **Realistic Patterns**: Includes normal variation and occasional spikes
- **Memory Management**: Automatically purges data older than 2 hours

## Browser Compatibility

### Fully Supported
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

### Minimum Requirements
- JavaScript enabled
- Canvas support (for charts)
- CSS Grid support
- ES6 support (classes, arrow functions)

## Troubleshooting

### Chart Not Displaying
**Issue**: Historical chart appears blank or shows error
**Solution**: 
- Ensure JavaScript is enabled
- Check browser console for errors
- Try refreshing the page
- Use a supported browser version

### Data Not Updating
**Issue**: Status shows "--" or doesn't refresh
**Solution**:
- Wait 5-10 seconds for initial data generation
- Click "Current Status" button to manually refresh
- Check browser console for JavaScript errors

### Responsive Layout Issues
**Issue**: Layout doesn't adapt to screen size
**Solution**:
- Ensure browser supports CSS Grid
- Try zooming out if content appears cut off
- Use a modern browser version

### Performance Issues
**Issue**: Application becomes slow over time
**Solution**:
- Refresh the page to clear accumulated data
- Close other browser tabs to free memory
- The application automatically manages memory by purging old data

## Customization

### Modifying Safety Thresholds
Edit the `RuleEngine` class methods in the JavaScript section:

```javascript
static evaluateTemperature(value) {
    if (value <= 70) return { status: 'normal', color: 'green' };
    if (value <= 85) return { status: 'warning', color: 'amber' };
    return { status: 'critical', color: 'red' };
}
```

### Adding New Machines
1. Add machine button to sidebar HTML
2. Update `machines` array in `DatabaseSimulator`
3. Add machine-specific characteristics in `generateSensorValue()`

### Changing Update Intervals
- **Data Generation**: Modify interval in `startDataGeneration()` (default: 5 seconds)
- **Auto-refresh**: Modify interval at bottom of script (default: 30 seconds)

## Architecture Overview

### Components
1. **DatabaseSimulator**: Generates and manages simulated sensor data
2. **RuleEngine**: Evaluates sensor values against safety thresholds
3. **Chart Management**: Handles historical data visualization
4. **UI Controllers**: Manages dynamic content updates and user interactions

### Data Flow
1. DatabaseSimulator generates realistic sensor data
2. RuleEngine evaluates data against safety thresholds
3. UI updates status indicators and sensor analysis
4. Chart.js renders historical trends
5. Auto-refresh cycle repeats every 30 seconds

## Support

For issues or questions:
1. Check the troubleshooting section above
2. Verify browser compatibility
3. Check browser developer console for error messages
4. Ensure the HTML file is complete and unmodified

---

**File**: `machine-monitor-dashboard.html`  
**Version**: 1.0  
**Dependencies**: Tailwind CSS (CDN), Chart.js (CDN)  
**License**: Open source - modify as needed for your use case