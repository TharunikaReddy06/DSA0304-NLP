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





        
