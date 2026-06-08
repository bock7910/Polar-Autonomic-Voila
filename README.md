# Polar H10 + Verity Sense Advanced Analysis Tool

A powerful Jupyter Notebook for analyzing simultaneous ECG (H10) and up to two PPG (Verity Sense) recordings from your custom Android app.

Designed for **active stand tests**, autonomic function testing, and multi-site perfusion analysis.

---

## Features

- **Synchronized plotting** of ECG + 1 or 2 PPG signals with hover values
- **Interactive segment marking** with 12 standard labels (Supine-Rest, Stand-Rest, Valsalva, HRDB, etc.)
- **Automatic maneuver detection** (stand/tilt events based on HR jumps)
- **Full HRV analysis** (time-domain and frequency-domain metrics via neurokit2)
- **Autonomic ratios**: Valsalva Ratio, E:I Ratio, 30:15 Ratio
- **Manual E:I Ratio** (precise trough/peak entry for any HRDB segment with graph click-to-fill)
- **Manual Valsalva Ratio** (NEW – one independent graph + 5 max/min pairs per Valsalva segment with click-to-fill)
- **Perfusion Index (PI)** calculation and **comparison between PPG locations**
- **Pulse Transit Time (PTT)** and **Pulse Arrival Time (PAT)** estimation
- **Professional PDF report** with demographics, locations, and results
- **Excel export** with multiple sheets (Demographics, Results, Raw Data, Manual_HRDB_EI, Manual_Valsalva)
- **Save / Load sessions** — continue analysis later
- **Clear & Start New** button for quick resets

---

## How to Use

### Step-by-Step Workflow

Upload Files  
Enter Subject Information (optional fields allowed)  
Select Sensor Locations  
View Synchronized Plot  
Mark Segments  
Run Analysis (Cell 7)  
**Run Cell 8 → Manual HRDB E:I Ratio**  
**Run Cell 9 → Manual Valsalva Ratio (NEW)**  
Compare Locations  
Export Results (Cell 10)

### New Manual Valsalva Ratio (Cell 9)

- Automatically creates **one section per Valsalva segment** (e.g. Supine-Valsalva1, Supine-Valsalva2, etc.)
- Each segment has:
  - Its own RR Interval graph (below the widgets)
  - Up to 5 independent pairs:
    - **Max Phase IV RR-Interval (Min HR)**
    - **Min Phase II/III RR-Interval (Max HR)**
- Use the 📍 button next to a field, then click any point on the graph **below** that section to auto-fill
- Or enter values manually
- Live calculation with exact format:

Max Phase IV RR-Interval (Min HR) #1 = "1000" msec     /     Min Phase II/III RR-Interval (Max HR) #1 = "600" msec     =     Valsalva Ratio #1 = "1.667"
...
Average Valsalva Ratio = "1.667"

- Results from all Valsalva segments are automatically saved to Excel (sheet `Manual_Valsalva`) and included in the PDF report

### Export Results (Cell 10)

Click Export Excel + PDF to generate:
- Professional PDF report (now includes both Manual HRDB E:I and Manual Valsalva sections)
- Excel file with Demographics, Results, Raw Data, **Manual_HRDB_EI**, and **Manual_Valsalva** sheets

---

## Tips for Best Results

- Use consistent timestamps from your Android app
- Mark clean segments (avoid movement artifacts when possible)
- For best HRV, use segments longer than 60 seconds when possible
- **For accurate manual ratios**: Use Cell 8 (HRDB) and Cell 9 (Valsalva). Click 📍 then click on the graph below each section
- Keep the tablet relatively still during recordings for cleaner PPG signals

---

## File Structure

Polar_Analysis_Folder/
├── Polar_Advanced_Analysis.ipynb     ← Main notebook
├── requirements.txt                  ← Dependencies (includes anywidget for reliable click handling)
├── README.md                         ← This file
├── Polar_.xlsx                      ← Generated Excel reports
├── Polar_.pdf                       ← Generated PDF reports
└── Polar_Session_*.pkl               ← Saved sessions


**Need Help?**

- Check the hover values on the plots for quick insights
- Use Auto Detect as a starting point for stand events
- For manual ratios: Click the 📍 button next to the field you want to fill, then click a point on the graph **below** that section
- Save your session frequently

Created for research and clinical autonomic testing.  
Enjoy your analysis!

