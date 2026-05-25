# Task 4 - AWS Lambda Serverless Function

## Objective

Build and deploy a serverless AWS Lambda function using Python to calculate the sum of two numbers.

---

## Technologies Used

- AWS Lambda
- Python
- JSON
- Cloud Computing

---

## Features

- Accepts input using JSON
- Performs addition operation
- Returns output in JSON format
- Fully serverless architecture

---

## Lambda Function Code

```python
def lambda_handler(event, context):

    num1 = event.get('num1')
    num2 = event.get('num2')

    total = num1 + num2

    return {
        "Sum": total
    }
