# Predictive-Maintenance-Analysis-for-Medical-Devices
This project analyzes medical device performance data to identify failure patterns, optimize maintenance schedules, and improve operational efficiency in healthcare environments.

# Python  Data generation
import pandas as pd
import numpy as np
import random
from datetime import datetime, timedelta

np.random.seed(42)

n = 200

device_types = ["Infusion Pump", "Monitor", "Ventilator", "ECG Machine"]
departments = ["ICU", "ER", "Surgery", "General Ward"]

data = []

for i in range(n):
    device_type = random.choice(device_types)
    dept = random.choice(departments)

    purchase_date = datetime(2018,1,1) + timedelta(days=random.randint(0, 2500))
    last_maintenance = purchase_date + timedelta(days=random.randint(30, 500))

    usage_hours = random.randint(2, 24)

    age_years = (datetime.today() - purchase_date).days / 365

    failure_count = int(age_years * random.uniform(0.5, 3))

    data.append([
        f"D{i:04d}",
        device_type,
        dept,
        purchase_date.date(),
        last_maintenance.date(),
        usage_hours,
        usage_hours * random.randint(100, 200),
        failure_count
    ])

df = pd.DataFrame(data, columns=[
    "Device_ID",
    "Device_Type",
    "Department",
    "Purchase_Date",
    "Last_Maintenance_Date",
    "Usage_Hours_Per_Day",
    "Total_Usage_Hours",
    "Failure_Count"
])

df.to_csv("../data/devices.csv", index=False)
df.head()

# Cleaning and EDA

import pandas as pd

df = pd.read_csv("../data/devices.csv")

df["Purchase_Date"] = pd.to_datetime(df["Purchase_Date"])
df["Last_Maintenance_Date"] = pd.to_datetime(df["Last_Maintenance_Date"])

# Feature Engineering
df["Device_Age_Years"] = (pd.Timestamp.today() - df["Purchase_Date"]).dt.days / 365
df["Days_Since_Maintenance"] = (pd.Timestamp.today() - df["Last_Maintenance_Date"]).dt.days
df["Failure_Rate"] = df["Failure_Count"] / df["Total_Usage_Hours"]

df.to_csv("../data/cleaned_devices.csv", index=False)

# ---------------- EDA ----------------

print(df.groupby("Device_Type")["Failure_Rate"].mean())

# SQL - Devices with highest failure rate

SELECT Device_Type,
       SUM(Failure_Count) * 1.0 / SUM(Total_Usage_Hours) AS failure_rate
FROM devices
GROUP BY Device_Type
ORDER BY failure_rate DESC;

# Risk Analysis
SELECT Department,
       AVG(Failure_Count) AS avg_failures
FROM devices
GROUP BY Department
ORDER BY avg_failures DESC;

# Maintainances Impact

SELECT d.Device_ID,
       COUNT(m.Maintenance_Date) AS maintenance_count,
       SUM(m.Downtime_Hours) AS total_downtime
FROM devices d
JOIN maintenance_logs m
ON d.Device_ID = m.Device_ID
GROUP BY d.Device_ID;
np.random.seed
