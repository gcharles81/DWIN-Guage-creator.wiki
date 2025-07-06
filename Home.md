Welcome to the DWIN-Guage-creator wiki!

Custom Gauge Image Generator & ICL Optimizer - User Manual
1. Prerequisites
Before using this application, ensure you have the following installed on your system:
- Python 3.8 or later
- pip (Python package installer)

Required Python libraries:
- streamlit
- matplotlib
- numpy
- python-docx (optional, for regenerating this manual)

Install all required packages with:
```
pip install streamlit matplotlib numpy python-docx
```
2. Introduction & DWIN HMI Context
This tool was built specifically to accelerate GUI development for DWIN HMI displays (https://www.dwin-global.com/). DWIN panels require pre-rendered PNG gauge assets and .icl binary modules mapped to flash blocks without overlaps. This application streamlines both tasks with a single Streamlit interface.
3. Getting Started
1. Clone the repository:
   git clone https://github.com/gcharles81/DW
[Manual_DWIN-Guage-creator_06.07.2025.pdf](https://github.com/user-attachments/files/21090575/Manual_DWIN-Guage-creator_06.07.2025.pdf)
IN-Guage-creator.git
   cd DWIN-Guage-creator

2. Install requirements:
   pip install -r requirements.txt

3. Launch the app:
   streamlit run app.py

4. Gauge Generator Tab
4.1 Live Preview Controls
- Gauge Value slider (0–99)
- Gauge Type: Round, Round Segmented, Linear, Linear Segmented
- Output Width/Height: sets the PNG export size
- Active/Inactive/Background Color pickers
- Enable 3D Effect: toggles lighting simulation
4.2 Round Gauge Settings
- Gauge Thickness (relative to radius)
- Start/End Angle in degrees
- Fill Direction: clockwise or counter-clockwise
- Debug Angle Markers for orientation
- Number of Segments & Gap (for segmented arc)
4.3 Linear Gauge Settings
- Gauge Thickness in pixels
- Orientation: horizontal or vertical
- Number of Segments & Gap (for segmented bar)
4.4 Labels & Export
- Show Gauge Value: overlays the numeric value
- Gauge Value Color picker
- Show Gauge Name: overlays custom text
- Gauge Name & Color picker
- Download Current Gauge: exports a single PNG
- Generate All Gauges (0–99): exports 100 PNGs in a ZIP
5. ICL Optimizer Tab
Upload your .icl files, specify the flash block range, and review both the original and optimized allocation tables. Overlaps or out-of-range files are flagged. After optimization, download the renamed .icl files (prefixed with their start block) in a ZIP archive.
5.1 Upload & Parameters
- Click 'Browse Files' to select one or more .icl modules.
- Set Start Block and End Block values.
- Click 'Process' to analyze.
5.2 Allocation Tables
- Original: shows file name, size, blocks needed, start/end, status.
- Optimized: shows new start/end and renamed files.
5.3 Visualization
A block map displays free (gray), occupied (blue), and error (red) regions for quick validation.
6. Tips & Troubleshooting
- Always leave 'Show Gauge Value/Name' OFF for linear gauges.
- If exports slow at high resolutions (>600px), reduce preview size.
- Ensure your .icl filenames are correctly named for predictable optimization.

