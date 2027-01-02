# Day 27 – AWS Lambda

**Name:** Giddalur Radhika  
**ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** AWS Lambda – Serverless Computing and Function URL

---

## 1. Introduction

AWS Lambda is a serverless computing service provided by Amazon Web Services (AWS). It allows developers to execute code without creating, managing, or maintaining servers.

With AWS Lambda, we upload our application code as a Lambda function and configure it to execute whenever it receives an event or request. AWS automatically manages the infrastructure, execution environment, and scaling.

In this practical session, we created a Python-based Lambda function, tested its execution using JSON input, monitored execution logs, configured a Function URL, and implemented a basic calculator.

## 2. What is AWS Lambda?

AWS Lambda is an event-driven compute service that runs code in response to events.

A Lambda function can be written using supported programming languages such as Python, Java, and Node.js.

Examples of AWS Lambda applications:

- Performing mathematical calculations.
- Processing files uploaded to Amazon S3.
- Responding to HTTP requests.
- Automating cloud operations.
- Processing application events.

## 3. Key Features of AWS Lambda

1. **Serverless Execution:** No need to provision or maintain servers.
2. **Automatic Scaling:** Automatically adjusts execution capacity according to incoming requests.
3. **Event-Driven Execution:** Functions can execute when an event or request occurs.
4. **Pay-per-Use:** Pricing is based on requests and execution duration, subject to AWS pricing and free-tier conditions.
5. **Multiple Runtimes:** Supports several programming languages.
6. **AWS Integration:** Integrates with services such as Amazon S3, API Gateway, and CloudWatch.

## 4. Important Components of AWS Lambda

| Component | Description |
|---|---|
| Lambda Function | Contains the code that performs a particular task. |
| Runtime | Provides the programming language environment. |
| Handler | Entry point that AWS Lambda invokes. |
| Event | Input data provided to the function. |
| Trigger | Event or service that invokes the function. |
| Execution Role | IAM role that provides permissions to the function. |
| CloudWatch Logs | Stores execution logs for monitoring and troubleshooting. |
| Function URL | Provides an HTTPS endpoint to invoke a Lambda function. |

## 5. Working of AWS Lambda

1. Open the AWS Management Console.
2. Navigate to the Lambda service.
3. Create a new Lambda function.
4. Select the programming language runtime.
5. Write the required application code.
6. Save and deploy the code.
7. Create a test event using JSON input.
8. Execute the Lambda function.
9. Verify the execution result.
10. Monitor the function using CloudWatch Logs.
11. Configure a Function URL if HTTP-based access is required.

## 6. Advantages of AWS Lambda

- Reduces server administration.
- Supports automatic scaling.
- Helps develop event-driven applications.
- Integrates with other AWS services.
- Suitable for lightweight backend operations.
- Allows developers to focus on application logic.

---

# 7. Practical Implementation – AWS Lambda

## Practical 1: Creating an AWS Lambda Function
<img width="1470" height="956" alt="Screenshot 2026-12-28 at 8 18 08 PM" src="https://github.com/user-attachments/assets/b5603924-a4e0-45b2-a3ba-2b2dd50e908b" />

### Step 1: Open AWS Management Console

1. Open a web browser.
2. Navigate to the AWS Management Console.
3. Sign in using your AWS account.
4. Use the search bar at the top of the console.
5. Search for **Lambda**.
6. Select the AWS Lambda service.
7. Open the Functions section from the navigation panel.

**Screenshot 01 – AWS Management Console and Lambda service**

<img width="1470" height="956" alt="Screenshot 2026-12-28 at 8 18 19 PM" src="https://github.com/user-attachments/assets/f839ef79-daf2-4c1f-bc89-00211e626d00" />

### Step 2: Start Creating a Lambda Function

1. In the Lambda dashboard, locate the Functions section.
2. Click the **Create function** button.
3. The function creation page will open.
4. Select the Author from scratch option.
5. This option allows us to create a new function without using an existing template.

**Screenshot 02 – Create Lambda Function**

<img width="1470" height="956" alt="Screenshot 2026-12-28 at 8 19 04 PM" src="https://github.com/user-attachments/assets/df71563b-06db-49fd-8eb1-409ffb39161f" />

### Step 3: Configure Function Details

1. Enter a suitable function name.
2. For example, use `Day27-BasicCalculator`.
3. Under Runtime, select the required Python version available in the console.
4. Keep the architecture and other settings at their appropriate defaults unless your practical requires changes.
5. Select or create an execution role with the required permissions.
6. Click **Create function**.

**Screenshot 03 – Lambda Function Configuration**

<img width="1470" height="956" alt="Screenshot 2026-12-28 at 8 19 31 PM" src="https://github.com/user-attachments/assets/f2beb97d-005f-4ce9-ab12-07ccf0721add" />

### Step 4: Open the Function Code Editor

1. After the function is created, AWS opens the function details page.
2. Navigate to the Code section.
3. Locate the inline code editor.
4. Open the default Python file, usually `lambda_function.py`.
5. Remove the default sample code if it is not required.
6. Enter the Python code for your task.

The handler name must match the configured handler in the Runtime settings.

**Screenshot 04 – Lambda Code Editor**

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/0fc8786f-3dff-4624-812d-851bb21f9fb1" />

### Step 5: Save and Deploy the Code

1. After writing the Python code, check the indentation.
2. Verify the function name and handler.
3. Click **Deploy** to save the updated code.
4. Wait for the successful deployment message.
5. The latest code is now available for execution.

**Screenshot 05 – Save and Deploy Lambda Code**

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/fe9c1060-4928-4887-9af7-8a00cd83fe70" />

### Step 6: Open the Test Section

1. Navigate to the Test tab or test event area.
2. Click **Create new event**.
3. Enter a suitable event name.
4. Select the required test event format.
5. Prepare the JSON input that will be passed to the Lambda function.

**Screenshot 06 – Create Test Event**

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/9af30dd5-e716-459f-a8d9-3ed9150a422f" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/e18c17f2-5acf-4986-949c-6093f0151639" />

### Step 7: Enter JSON Test Event

1. Enter the required input in JSON format.
2. Ensure that the JSON structure is valid.
3. The event data will be passed to the Lambda handler.
4. Save the test event.

Example JSON event:

```json
{
  "num1": 20,
  "num2": 10,
  "operation": "add"
}
```

The function receives these values through the `event` parameter.

**Screenshot 07 – JSON Test Event Input**

<img width="1470" height="956" alt="Screenshot 2026-12-28 at 8 28 52 PM" src="https://github.com/user-attachments/assets/8faf6b44-98da-45b1-bcf7-5579fc5c45af" />

### Step 8: Execute the Lambda Function

1. After saving the test event, click **Test** or **Save and test**, depending on the console layout.
2. AWS Lambda invokes the configured handler.
3. The Python code processes the JSON input.
4. Wait for the execution to complete.

**Screenshot 08 – Lambda Function Execution**

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/1d99ef67-4f2c-4141-a410-da98217390e7" />

### Step 9: Verify the Execution Result

1. Check the execution result displayed by the Lambda console.
2. Verify the returned response.
3. Confirm that the function processed the input correctly.
4. Check the execution status and any error messages.

For the sample addition input, the expected calculation result is `30`.

**Screenshot 09 – Lambda Execution Result**

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/278c0a6a-ad54-4acf-bd6c-867dca36b137" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/f0e148ca-22c7-4670-ac7b-917c7a9c9e1d" />

### Step 10: Monitor Lambda Execution Logs

1. Open the Monitor tab in the Lambda function page.
2. Locate the CloudWatch metrics and logs section.
3. Select **View CloudWatch logs**.
4. Open the latest log stream.
5. Review the execution details.
6. Check the printed messages, duration, and any reported errors.

CloudWatch Logs help identify problems such as missing event fields, invalid input, and Python execution errors.

**Screenshot 10 – CloudWatch Execution Logs**

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/939d9f44-4d9d-4f4f-a7a6-44ffa6019cda" />

---

## 8. Practical 2: Configuring AWS Lambda Function URL

A Lambda Function URL provides an HTTPS endpoint that can invoke a Lambda function directly.

It is useful when an application or HTTP client needs to send requests to a Lambda function.

### Step 11: Open Function URL Configuration

1. Return to the Lambda function details page.
2. Open the **Configuration** tab.
3. Find **Function URL** in the configuration options.
4. Click the Function URL section.
5. Select **Create function URL** or **Edit**, depending on whether a URL already exists.

**Screenshot 11 – Function URL Configuration**

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/468c5491-40be-477f-9842-f86b6eb782bb" />

### Step 12: Select Authentication Type

1. Locate the Auth type setting.
2. The available options may include AWS_IAM and NONE.
3. The reference practical uses **NONE**.
4. Understand that NONE allows requests without AWS IAM authentication.
5. Do not use this option for sensitive or production functions without suitable additional protections.
6. Review the configuration before saving.

**Important:** A public Function URL can allow anyone who obtains the URL to invoke the function. Use suitable authorization and avoid exposing sensitive information.

**Screenshot 12 – Function URL Authentication**

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/f22d5c94-c4e5-4da7-a495-72acbc5c478a" />

### Step 13: Generate and Verify Function URL

1. Save the Function URL configuration.
2. Wait for AWS to create the endpoint.
3. Locate the generated HTTPS URL.
4. Copy the URL for testing.
5. Keep the URL private if it provides access to an unrestricted function.
6. Verify that the endpoint is configured successfully.

**Screenshot 13 – Generated Lambda Function URL**

<img width="1470" height="956" alt="Screenshot 2026-12-28 at 8 32 36 PM" src="https://github.com/user-attachments/assets/e5e71e9d-5a56-40ef-9934-1a2467cd9ef4" />

**Screenshot 14 – Function URL Details**

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/8b4846c7-5c61-419b-bf2c-716158099276" />

---

# 9. Practical 3: Implementing a Basic Calculator Using AWS Lambda

## Objective

To create a Python-based AWS Lambda function that performs basic mathematical operations using input values received through a JSON event.

The calculator supports:

- Addition
- Subtraction
- Multiplication
- Division
- Square of a number

## Step 14: Understand the Calculator Task

The Lambda function receives input values such as `num1`, `num2`, and `operation`.

Based on the operation received, the function performs the corresponding calculation and returns a JSON response.

Example input:

```json
{
  "num1": 20,
  "num2": 10,
  "operation": "add"
}
```

Expected result:

```json
{
  "statusCode": 200,
  "body": "{\"result\": 30}"
}
```

**Screenshot 15 – Calculator Task and Input**

<img width="1091" height="602" alt="image" src="https://github.com/user-attachments/assets/7714801b-a9b0-400e-9466-bed51e275e0e" />

## Step 15: Write the Python Calculator Code

Open the Lambda code editor and enter the following code in `lambda_function.py`.

```python
import json

def lambda_handler(event, context):
    try:
        operation = event.get("operation")

        if operation == "square":
            num = event.get("num")

            if num is None:
                raise ValueError("num is required")

            result = num * num

        else:
            num1 = event.get("num1")
            num2 = event.get("num2")

            if num1 is None or num2 is None:
                raise ValueError("num1 and num2 are required")

            if operation == "add":
                result = num1 + num2

            elif operation == "subtract":
                result = num1 - num2

            elif operation == "multiply":
                result = num1 * num2

            elif operation == "divide":
                if num2 == 0:
                    raise ValueError("Cannot divide by zero")

                result = num1 / num2

            else:
                raise ValueError("Invalid operation")

        return {
            "statusCode": 200,
            "body": json.dumps({
                "result": result
            })
        }

    except (ValueError, TypeError) as error:
        return {
            "statusCode": 400,
            "body": json.dumps({
                "error": str(error)
            })
        }
```

### Explanation of the Code

1. `import json` – Imports Python's JSON module to format the response.
2. `lambda_handler(event, context)` – Defines the Lambda handler function.
3. `event.get()` – Reads the values supplied in the JSON event.
4. `operation` – Identifies the mathematical operation.
5. `if` and `elif` – Select the calculation to perform.
6. `result` – Stores the calculated value.
7. `json.dumps()` – Converts the response data into JSON text.
8. `statusCode: 200` – Indicates successful execution.
9. `statusCode: 400` – Indicates invalid input or an unsupported operation.

**Screenshot 16 – Python Calculator Code**

<img width="1123" height="592" alt="image" src="https://github.com/user-attachments/assets/a52b14e9-d0f0-41af-b924-f4cbba5e3917" />

## Step 16: Deploy the Calculator Code

1. Verify that the complete code is entered.
2. Check the indentation carefully.
3. Confirm that the handler is configured as `lambda_function.lambda_handler`.
4. Click **Deploy**.
5. Wait for the deployment confirmation.
6. Open the Test tab to test the calculator.

**Screenshot 17 – Deploy Calculator Code**
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/db28566d-bfdd-481f-b70e-5a2c900cd24e" />

<img width="1097" height="586" alt="image" src="https://github.com/user-attachments/assets/aff7da9d-8dea-4127-a1b8-759945be26e5" />

## Step 17: Test Addition

Enter the following JSON event:

```json
{
  "num1": 20,
  "num2": 10,
  "operation": "add"
}
```

Expected result:

```json
{
  "statusCode": 200,
  "body": "{\"result\": 30}"
}
```

**Addition Test Result**


## Step 18: Test Subtraction

Enter the following JSON event:

```json
{
  "num1": 20,
  "num2": 10,
  "operation": "subtract"
}
```

Expected result: `10`.

**Subtraction Test Result**


## Step 19: Test Multiplication

Enter the following JSON event:

```json
{
  "num1": 20,
  "num2": 10,
  "operation": "multiply"
}
```

Expected result: `200`.

**Multiplication Test Result**


## Step 20: Test Division

Enter the following JSON event:

```json
{
  "num1": 20,
  "num2": 10,
  "operation": "divide"
}
```

Expected result: `2`.

**Screenshot 21 – Division Test Result**

<img width="1092" height="392" alt="image" src="https://github.com/user-attachments/assets/44533c16-eb48-4e37-ab57-2faa060b002d" />

## Step 21: Test Square Operation

Enter the following JSON event:

```json
{
  "num": 5,
  "operation": "square"
}
```

Expected result: `25`.

**Test Result**

<img width="1097" height="586" alt="image" src="https://github.com/user-attachments/assets/49e71f2b-b979-47e8-9b16-714f9f22171f" />

## Step 22: Test Invalid Input

To verify error handling, test an unsupported operation.

Example:

```json
{
  "num1": 20,
  "num2": 10,
  "operation": "modulus"
}
```

Expected response:

```json
{
  "statusCode": 400,
  "body": "{\"error\": \"Invalid operation\"}"
}
```


## Step 23: Test Division by Zero

Enter:

```json
{
  "num1": 20,
  "num2": 0,
  "operation": "divide"
}
```

Expected response:

```json
{
  "statusCode": 400,
  "body": "{\"error\": \"Cannot divide by zero\"}"
}
```

This test verifies that the function handles invalid division safely instead of stopping with an unhandled error.

**Screenshot 24 – Division by Zero Error Handling**

<img width="1162" height="596" alt="767608864-49ca5e7d-0ba6-4312-b747-907502a2441b" src="https://github.com/user-attachments/assets/583fff04-1c13-45ab-9fd9-acb03f9f5fe2" />

---

## 10. Testing the Calculator Through Function URL

The Function URL can also be used to invoke the Lambda function through an HTTP client.

For the calculator function, configure the handler to process the HTTP request body when using the Function URL.

Example request body:

```json
{
  "num1": 20,
  "num2": 10,
  "operation": "add"
}
```

The HTTP client should send a POST request with the header:

```text
Content-Type: application/json
```

The Lambda handler must read the JSON data from `event["body"]` for Function URL requests. The direct Lambda console test event and the Function URL event have different structures.

**Screenshot 25 – Function URL Calculator Request**

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/44e72ee1-a534-430e-ac98-d7240b8d804d" />

**Screenshot 26 – Function URL Calculator Response**

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/082c5881-a1d3-49e4-ad1a-7a16228a36d8" />

---

## 11. Troubleshooting AWS Lambda

| Problem | Possible Reason | Solution |
|---|---|---|
| Internal Server Error | Python code error or incorrect event structure | Check the handler code and CloudWatch logs. |
| KeyError | Required event key is missing | Validate the JSON input before accessing values. |
| Handler not found | Incorrect handler configuration | Set the correct handler name. |
| Invalid JSON | Incorrect JSON formatting | Check commas, quotation marks, and braces. |
| Access Denied | Missing IAM permissions | Review the execution role permissions. |
| Function URL error | Incorrect HTTP method or request body | Check the request format and handler logic. |
| Deployment issue | Code or runtime configuration problem | Review the deployment message and function settings. |

## 12. Result

The AWS Lambda function was created successfully and tested using Python.

The practical demonstrated:

- Creating and configuring a Lambda function.
- Selecting the Python runtime.
- Writing and deploying Python code.
- Creating and executing JSON test events.
- Monitoring execution through CloudWatch Logs.
- Configuring a Lambda Function URL.
- Performing basic calculator operations.
- Handling invalid operations and division by zero.

## 13. Learning Outcomes

After completing this practical, I understood:

1. The concept of serverless computing.
2. How AWS Lambda functions are created.
3. How Python code executes inside Lambda.
4. How JSON event data is passed to a Lambda handler.
5. How to test Lambda functions using the AWS Console.
6. How to monitor execution using CloudWatch Logs.
7. How to configure a Function URL.
8. How to implement a basic calculator using Lambda.

## 14. Conclusion

AWS Lambda is a useful serverless computing service that allows developers to execute code without managing servers.

Through this practical, I learned how to create a Python-based Lambda function, deploy code, pass JSON input, execute mathematical operations, monitor logs, and configure a Function URL.

This practical helped me understand how serverless applications can be developed and integrated with AWS services for automated and scalable application execution.

---

