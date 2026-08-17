# Loan Interest Calculator

A simple Python program that calculates the **simple interest** on a loan and determines the **total amount to be repaid**.

## Features

* Takes the loan amount as input.
* Takes the annual interest rate as input.
* Takes the loan period in years.
* Calculates the total interest.
* Calculates the total repayment amount.

## Code

```python
loan = int(input("Enter loan amount: "))
rate = float(input("Enter interest rate (%): "))
time = int(input("Enter loan period (years): "))

interest = (loan * rate * time) / 100
total = loan + interest

print("Interest =", interest)
print("Total amount to repay =", total)
```


## Example

```text
Enter loan amount: 100000
Enter interest rate (%): 8
Enter loan period (years): 3

Interest = 24000.0
Total amount to repay = 124000.0
```

## Formula

The program uses the **Simple Interest** formula:

**Simple Interest = (Principal × Rate × Time) / 100**

Where:

* **Principal** = Loan amount
* **Rate** = Annual interest rate
* **Time** = Loan period in years

The total repayment is calculated as:

**Total Amount = Loan Amount + Interest**

## Requirements

* Python 3.x
* No external libraries are required.

## Future Improvements

* Add monthly EMI calculation.
* Add input validation for negative values.
* Support decimal loan periods.
* Format the output as currency.
* Add compound-interest calculations.

## Author

**Your Name**
