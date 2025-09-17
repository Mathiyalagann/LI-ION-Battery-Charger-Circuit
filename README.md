# Li-Ion Battery Charger Circuit – PCB Design

## 📌 Overview
This project is a PCB design for a **Li-Ion Battery Charging Circuit.** The design uses a charging controller IC along with protection diodes, capacitors, and indicators to safely charge a single-cell Li-Ion batter

## 🛠 Tools Used
- EasyEDA (schematic & PCB design)  

## ⚡ Circuit Description

- DC input is given through the connector.
- 1N5822 diode protects against reverse polarity.
- TP5100 IC controls the charging process using CC/CV method.
- Battery is connected at the output connector.
- LEDs indicate charging and full-charge status.
- Capacitors are used for filtering and voltage stability.

## 📂 Repository Structure
- **schematic And BOM/** → schematic diagram (PDF) And BOM file.
- **pcb_layout/** → PCB layout images  
- **gerber_files/** → Fabrication-ready files for PCB manufacturing  
- **3D View/** → project 3D view images.  

## 🔧 Features

1. Based on TP5100 charger IC
2. Safe constant-current .
3. LED indicators for charging and standby status
4. Schottky diode (1N5822) for reverse protection
 5. Compact and efficient PCB layout in EasyEDA

🖥️ Designed in EasyEDA

## 📸 Project Images
## Top-Layout :
![top-layout](LAYOUT/top-layout.jpg)

## Top-3D-View :
![Top-3D-View](<3D MODEL/top-3D.jpg>)


## 📄 License
This project is shared for educational and learning purposes.
