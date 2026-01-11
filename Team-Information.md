# team_info.py

team = [
    {"Sl.No": 1, "Name": "Junjappa", "Roll No": 1921, "Email": "01fe25bec333@kletech.ac.in"},
    {"Sl.No": 2, "Name": "Shivanand", "Roll No": 1925, "Email": "01fe25bec337@kletech.ac.in"},
    {"Sl.No": 3, "Name": "Bhagyalakshmi", "Roll No": 1922, "Email": "01fe25bec334@kletech.ac.in"},
    {"Sl.No": 4, "Name": "Ananya", "Roll No": 1923, "Email": "01fe25bec335@kletech.ac.in"},
    {"Sl.No": 5, "Name": "Mallikarjun", "Roll No": 1920, "Email": "01fe25bec332@kletech.ac.in"},
    {"Sl.No": 6, "Name": "Swaroop", "Roll No": 1913, "Email": "01fe25bec382@kletech.ac.in"},
]

print("Team Information:\n")
for member in team:
    print(f"{member['Sl.No']}. {member['Name']} | Roll No: {member['Roll No']} | Email: {member['Email']}")




