# AI Incident Database (AIID) & AIAAIC Data Pipeline

A data ingestion and exploratory analysis notebook that combines two complementary AI incident datasets — the **AI Incident Database (AIID)** and the **AIAAIC Repository** — into a unified, analysis-ready format.

---

## Overview

This project loads, cleans, and explores structured records of real-world AI harms and controversies from two public sources. The notebook merges and inspects the combined dataset, produces frequency visualizations of key fields (external harms, deployers, sectors, etc.), and exports a clean consolidated spreadsheet for downstream analysis.

---

## Data Sources

### 1. AIAAIC Repository (`AIAAIC_Incidents.csv`)
The [AI, Algorithmic, and Automation Incidents and Controversies (AIAAIC)](https://www.aiaaic.org/) repository tracks AI-related incidents with rich structured metadata. Each row represents a single incident and includes:

| Column | Description |
|---|---|
| `AIAAIC ID#` | Unique incident identifier |
| `Headline` | Short incident title |
| `Occurred` | Year the incident took place |
| `Country(ies)` | Country or countries affected |
| `Sector(s)` | Industry sector (e.g., Health, Automotive, Media) |
| `Deployer(s)` | Organization or individual that deployed the AI system |
| `Developer(s)` | Organization that developed the AI system |
| `System name(s)` | Name of the AI system involved (e.g., ChatGPT, Waymo Driver) |
| `Technology(ies)` | AI technology type (e.g., Generative AI, Self-driving system, ALPR) |
| `Purpose(s)` | Intended use of the system |
| `News trigger(s)` | What brought the incident to public attention |
| `Issue(s)` | Ethical/governance categories raised (e.g., Accountability, Safety, Privacy) |
| `External harms` | Individual, Societal, or Environmental harms caused |
| `Internal impacts` | Strategic, Operational, Financial, or Legal impacts on organizations |
| `Summary/links` | URL to the full AIAAIC incident record |

### 2. AI Incident Database (`AIID`)
The [AI Incident Database](https://incidentdatabase.ai/) catalogs documented harms from AI deployment in the real world. Fields include:

| Column | Description |
|---|---|
| `Incident ID` | Unique identifier (e.g., "Incident 23") |
| `Title` | Incident title |
| `Description` | Full narrative description of the incident |
| `Date` | Date the incident occurred |
| `Alleged Deployer of AI System` | Entity that deployed the system |
| `Alleged Developer of AI System` | Entity that built the system |
| `Alleged Harmed or Nearly Harmed Parties` | Who was affected |
| `Implicated Systems` | Named AI systems involved |

Combined, the two datasets span **2,000+ incident records** ranging from 2015 through 2025.

---

## Pipeline

### 1. Load & Clean AIAAIC Data
The CSV export has a non-standard header layout (header stored in the first data row). The notebook corrects this:
```python
df.columns = df.iloc[0]
df = df[1:].reset_index(drop=True)
```

### 2. Load AIID Data
The AIID data is loaded separately and displayed for inspection, covering 1,285 incidents from 2015 to late 2025.

### 3. Exploratory Visualization
Horizontal bar charts using `seaborn` display the top 20 values for key categorical fields, including:
- **External harms** — most frequently recorded harm types across incidents
- **Alleged Deployers** — organizations most often cited as deploying implicated AI systems

```python
top_n = 20
counts = df['External harms'].value_counts()
plot_counts = counts.iloc[:top_n]
sns.barplot(x=plot_counts.values, y=plot_counts.index, palette="crest_r")
```

### 4. Export
The cleaned AIID DataFrame is exported to Excel for use in further analysis:
```python
df.to_excel("Incidents.xlsx", index=False)
```

---

## Example Incidents

| Source | Incident | Year | Technology | Key Harm |
|---|---|---|---|---|
| AIAAIC | Waymo robotaxi kills San Francisco contractor | 2025 | Self-driving system | Loss of life |
| AIAAIC | ChatGPT encourages violent stalker | 2025 | Generative AI | Harassment, intimidation |
| AIAAIC | Google AI agent deletes user's hard drive | 2025 | Agentic AI | Property damage, financial loss |
| AIAAIC | US license plate readers monitor protesters | 2025 | ALPR | Loss of rights/freedoms |
| AIID | Uber AV kills pedestrian in Arizona | 2018 | Autonomous vehicle | Loss of life |
| AIID | YouTube Kids shows inappropriate content | 2015 | Recommendation system | Child safety |
| AIID | Gender biases in Google Image Search | 2015 | Image search | Discrimination |

---

## Requirements

```
pandas
seaborn
matplotlib
openpyxl
```

Install with:
```bash
pip install pandas seaborn matplotlib openpyxl
```

---

## Usage

1. Place `AIAAIC_Incidents.csv` in the path referenced in the notebook (or update the path variable):
   ```python
   path = 'path/to/AIAAIC_Incidents.csv'
   ```

2. Place the AIID data file in the appropriate location and update its path similarly.

3. Run `AIID_1.ipynb` from top to bottom.

4. The cleaned AIID data will be saved as `Incidents.xlsx` in the working directory.

> **Note:** The raw data files are not included in this repository. The AIAAIC dataset can be accessed at [aiaaic.org](https://www.aiaaic.org/aiaaic-repository), and the AIID dataset at [incidentdatabase.ai](https://incidentdatabase.ai/).

---

## Project Structure

```
.
├── AIID_1.ipynb             # Main analysis notebook
├── Incidents.xlsx           # Exported AIID data (generated on run)
├── README.md                # This file
└── data/                    # (Not included) Raw source files
    └── AIAAIC_Incidents.csv
```
