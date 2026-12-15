def calculate_bmi(weight, height):
    return weight / (height ** 2)

def bmi_category(bmi):
    if bmi < 18.5:
        return "You're Underweight!"
    elif 18.5 <= bmi < 24.9:
        return "You're Healthy!"
    elif 25 <= bmi < 29.9:
        return "You're Overweight!"
    else:
        return "You're Obese!"

def main():
    print("Welcome to the BMI Machine")
    try:
        weight = float(input("Enter your weight in kilograms: "))
        height = float(input("Enter your height in meters: "))
        
        bmi = calculate_bmi(weight, height)
        category = bmi_category(bmi)

        print(f"Your BMI is: {bmi:.2f}")
        print(f"Category: {category}")
    except ValueError:
        print("Please enter valid numbers for weight and height. Restart the app to try again.")

if __name__ == "__main__":
    main()
