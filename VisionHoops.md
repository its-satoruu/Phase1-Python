# Phase1-Python
print("Welcome to VisionHoops!!")
print()
print()

def full_name(first,last):
  printedlist = []
  first.capitalize()
  last.capitalize()
  return first + " " + last
f = input("Enter your first name:")
l = input("Enter your last name:")
username=input("Enter your username:")
password=input("Enter your password:")
confirm_password=input("Confirm your password:")
while password!=confirm_password:
  print("Passwords don't match!")
  confirm_password=input("Confirm your password again:")


print("Thank you,",full_name(f,l), ",for signing up for VisionHoops!")
print()
print(f"Your new username is {username}.")
print()
print()
print("Time to check up on today's session:")
print()
    

def calc_accuracy(makes,attempts):
  if attempts==0 or makes==0:
    percentage==0.0
  percentage = (makes/attempts)*100
  return round(percentage,1)

def get_feedback(pct,effort,problem):
  feedback = []
  
  if effort=="Easy":
    feedback.append("Great work today and awesome energy conservation!!")
  elif effort=="Medium":
    feedback.append("Nice work today. Make sure to practice consistently!")
  else:
    feedback.append("It's alright. You can practice and eat healthy food to maintain your energy.")
  
  if pct<=50:
    feedback.append("Don't worry. Practice and effort makes perfect. Make sure to ficus on form shooting and power caliberation drills.")
  elif pct>50 and pct<=75:
    feedback.append("Nice session today. Great work out there!")
  else:
    feedback.append("Awesome session today!! You totally nailed it. Make sure to show up tomorrow to continue your consistency. Practice makes perfect!")
  
  if problem=="Power caliberation" or problem=="Rim scams and back rims":
    feedback.append("Tomorrow, add 40 power caliberation shots to your workout, starting from a foot from the rim and take a step back every 10 makes. You can do this!")
  elif problem=="Touch off board":
    feedback.append("Remember to practice form shooting and mikan drills, 25 normal and 25 reverse using both left and right hands alternately.")
  else:
    feedback.append("Practice one-dribble into a shot. You can do it from a few feet away from the rim until you get used to it. 8 makes on each side of the rim: front and 90s. You got this!")
  return "\n-".join(feedback)


m = int(input("Enter the number of makes:"))
a = int(input("Enter the number of attempts:"))
effort = input("Enter the effort applied (Easy/Medium/Hard):").strip().capitalize()
problem = input("Enter the main problem you faced today (Power caliberation/Touch off board/Balance/Timing):").strip().capitalize()
print()
acc = calc_accuracy(m,a)


print(f"Your accuracy today is {acc}%.")
print()
print("Coach feedback:\n-" + get_feedback(acc,effort,problem))
print()
print()
print("Thank you for using VisionHoops today! Be sure to check in for your latest training updates. Practice makes perfect!")


  
