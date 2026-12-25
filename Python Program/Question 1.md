import re

emails = [
    "student@gmail.com",
    "user123@yahoo.com",
    "invalid-email@",
    "admin@company"
]

pattern = r'^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'

for email in emails:
    if re.match(pattern, email):
        print(email, "- Valid Email")
    else:
        print(email, "- Invalid Email")


Output:
<img width="2560" height="1188" alt="Screenshot 2026-12-24 224941" src="https://github.com/user-attachments/assets/7f20222c-ad33-4f6c-8c0a-d00f3a3fa00a" />






        
