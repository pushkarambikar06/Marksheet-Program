# Marksheet-Program
In This Program We can Calculate The Percentage And Check The Grade Based On Their Percentage There Are Four Subject In This Program 1) Physics 2) Chemistry 3)Math 4)English Student Only Has To Enter The Marks That He Has Score In The Four Subjects


#Marks Sheet
Phy = int(input("Enter The Marks You Got In Physics: "))
Math = int(input("Enter The Marks You Got In Maths: "))
Chem = int(input("Enter The Marks You Got In Chem: "))
Eng = int(input("Enter The Marks You Got In Eng: "))
Percentage = (Phy + Math + Chem + Eng) / 400 * 100
if Phy > 40 and Math > 40 and Chem > 40 and Eng > 40:
    print(f"The Percentage Is: {Percentage}")
else:
    print("Sorry You Are Failed, Better Luck Next Time")

#Checking In Which Subject He Or She Is Failed
if Phy <40 :
    print("You Are Failed In Physics")
if Math <40 :
    print("You Are Failed In Math")
if Chem <40 :
    print("You Are Failed In Chem")
if Eng <40 :
    print("You Are Failed In Eng")

#Checking In Which Grade He Or She Is Coming
if (Percentage > 90 and Percentage < 100):
    print("Your Grade Is A")
if (Percentage > 80 and Percentage < 90):
    print("Your Grade Is B")
if (Percentage > 70 and Percentage < 80):
    print("Your Grade Is C")
if (Percentage > 60 and Percentage < 70):
    print("Your Grade Is D")
if (Percentage > 50 and Percentage < 60):
    print("Your Grade Is E")
if (Percentage > 40 and Percentage < 50):
    print("Your Grade Is F")
