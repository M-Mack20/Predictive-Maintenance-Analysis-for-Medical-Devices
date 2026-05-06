# Predictive-Maintenance-Analysis-for-Medical-Devices
This project analyzes medical device performance data to identify failure patterns, optimize maintenance schedules, and improve operational efficiency in healthcare environments.
import pandas as pd
import numpy as np
import random
from datetime import datetime, timedelta

np.random.seed(42)

n = 200  # number of devices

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
        round(usage_hours * random.randint(100, 200)),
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

df.head()
