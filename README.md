# Daikibo Company – Global Factory Analysis
<img width="1908" height="1005" alt="image" src="https://github.com/user-attachments/assets/1913238d-70b8-490e-a95b-0951863140de" />


## 🌍 Overview
This project analyzes downtime across Daikibo’s global factories and equipment types using Tableau.  
Data is provided in JSON format and visualized in a Tableau dashboard.

## 📂 Project Structure
The repository is organized as follows:

```plaintext
daikibo-factory-downtime-analysis/
│
├── data/
│   └── factory_downtime.json
├── tableau/
│   └── daikibo_dashboard.twbx
├── images/
│   └── dashboard_preview.png
├── docs/
│   └── report.md
├── README.md
├── LICENSE
└── .gitignore

## 🌍 About the Company
**Daikibo** operates multiple factories worldwide, each equipped with various production machines. These machines occasionally break down, causing **downtime** in manufacturing processes.  

## 📂 Data Source
Telemetry data collected from Daikibo factories is provided in a **JSON file**. Each machine regularly logs its operational status, including downtime events.  

## 📊 Visualization
The data was transformed into a **Tableau dashboard** for clear visual insights. The dashboard highlights:

- **Down Time per Factory** – total downtime across each factory.  
- **Down Time per Device Type** – downtime categorized by equipment type.  

## 🏭 Factories
Daikibo’s major factories include:
- Daikibo Factory Meiyo (Tokyo, Japan)  
- Daikibo Factory Seiko (Osaka, Japan)  
- Daikibo Berlin (Berlin, Germany)  
- Daikibo Shenzhen (Shenzhen, China)  

## ⚙️ Equipment Types
The dashboard tracks downtime for key equipment:
- AirWrench  
- CNC  
- ConveyorBelt  
- Furnace  
- HeavyDutyDrill  
- LaserCutter  
- LaserWelder  
- MetalPress  
- SpotWelder  

## 📈 Findings
From the visualization:
- Certain factories show significantly higher downtime.  
- Specific equipment types (e.g., **CNC** or **ConveyorBelt**) contribute more to downtime compared to others.  
- Tableau makes it easy to identify which factory or machine type is most problematic.  

## ✅ Conclusion
With Tableau insights, Daikibo can:
- Pinpoint factories with lower production efficiency,  
- Identify machines that frequently fail,  
- Optimize maintenance schedules and improve overall productivity.  
