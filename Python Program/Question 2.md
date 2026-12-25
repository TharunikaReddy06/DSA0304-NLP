import re

inputs = [
    ("9876543210", "Mobile"),
    ("5123456789", "Mobile"),
    ("CUST1025", "Customer ID"),
    ("CUST123", "Customer ID")
]

mobile_pattern = r'^[6-9][0-9]{9}$'
customer_pattern = r'^CUST[0-9]{4}$'

for value, task in inputs:
    if task == "Mobile":
        pattern = mobile_pattern
    else:
        pattern = customer_pattern

    if re.match(pattern, value):
        print(value, "- Valid", task)
    else:
        print(value, "- Invalid", task)

Output:
<img width="2058" height="1218" alt="Screenshot 2026-12-24 225552" src="https://github.com/user-attachments/assets/1b417211-6076-4d70-9ec4-1c5adf097141" />

