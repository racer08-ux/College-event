# College Event Registration Counter

print("Welcome to College Event Registration")  # Display welcome message
count = 0  # Initialize participant count
n = int(input("Enter number of students: "))  # Get total students
for i in range(n):  # Repeat registration for each student

    name = input("Enter student name: ")  # Get student name

    print(name, "registered successfully!")  # Confirm registration

    count = count + 1  # Increase participant count
print("Total registered participants:", count)  # Display total count

