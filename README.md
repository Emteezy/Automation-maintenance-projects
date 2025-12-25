# Industrial Engineering Projects

A collection of practical automation and maintenance engineering projects demonstrating real-world industrial systems and best practices.

## Projects

### 1. Automation Controls Demo
**Location:** `automation_controls_demo/`

A full-featured industrial PLC and SCADA system simulation with real-time control, HMI dashboard, and industrial communication protocols.

**Features:**
- Soft PLC controller with scan-based logic
- Multi-mode operation (AUTO/MANUAL/FAULT)
- HMI/SCADA dashboard
- Modbus TCP and OPC UA servers
- Alarm management system
- Data historian and trending

**Quick Start:**
```bash
cd automation_controls_demo
docker-compose up -d
```
Access at http://localhost:8501

[📖 Full Documentation](automation_controls_demo/README.md)

---

### 2. Maintenance CMMS
**Location:** `maintenance_cmms_demo/`

A comprehensive Computerized Maintenance Management System for asset tracking, preventive maintenance, and reliability analysis.

**Features:**
- Asset management with criticality tracking
- PM scheduling and work order management
- Downtime tracking and analysis
- KPI dashboard (MTTR, MTBF, availability)
- Spare parts inventory
- Root cause analysis tools

**Quick Start:**
```bash
cd maintenance_cmms_demo
docker-compose up -d
docker-compose exec cmms_api python seed_data.py
```
Access at http://localhost:8502

[📖 Full Documentation](maintenance_cmms_demo/README.md)

---

## Technology Stack

- **Backend:** Python, FastAPI, SQLite
- **Frontend:** Streamlit
- **Industrial Protocols:** Modbus TCP, OPC UA
- **Containerization:** Docker, Docker Compose
- **Testing:** pytest

## Running All Projects

```bash
# Clone the repository
git clone https://github.com/Emteezy/Automation-maintenance-projects.git
cd Automation-maintenance-projects

# Run automation demo
cd automation_controls_demo
docker-compose up -d

# Run maintenance CMMS (in another terminal)
cd ../maintenance_cmms_demo
docker-compose up -d
```

## Project Structure

```
Automation-maintenance-projects/
├── automation_controls_demo/
│   ├── src/
│   │   ├── soft_plc/          # PLC logic
│   │   ├── comms/             # Modbus/OPC UA
│   │   └── plant_sim/         # Plant simulator
│   ├── app/                   # HMI dashboard
│   └── tests/                 # Test suite
│
└── maintenance_cmms_demo/
    ├── src/
    │   ├── models.py          # Database models
    │   ├── api.py             # FastAPI backend
    │   └── kpi_calculator.py  # Metrics
    ├── app/                   # CMMS dashboard
    └── tests/                 # Test suite
```

## Skills Demonstrated

- **Automation Engineering:** PLC programming, SCADA development, industrial protocols
- **Maintenance Engineering:** CMMS implementation, PM planning, reliability analysis
- **Software Development:** API design, database modeling, testing
- **Industrial IT:** Modbus TCP, OPC UA, data historians
- **DevOps:** Docker containerization, multi-service orchestration

## Testing

Each project includes a comprehensive test suite:

```bash
# Test automation controls
cd automation_controls_demo
pytest tests/ -v

# Test CMMS
cd maintenance_cmms_demo
pytest tests/ -v
```

## License

MIT License - see individual project folders for details.

## Contact

For questions or collaboration opportunities, please reach out through GitHub.

