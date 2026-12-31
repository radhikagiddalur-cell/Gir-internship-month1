# Day 27 – AWS Lambda

**Name:** Giddalur Radhika  
**ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** AWS Lambda

---

## Introduction

AWS Lambda is a serverless compute service provided by Amazon Web Services (AWS). It lets us run code without provisioning, managing, or maintaining a server. We upload code as a Lambda function and AWS runs it when the function is invoked by a test event, an application, or an integrated AWS service.

AWS manages the underlying infrastructure and automatically scales function execution according to incoming requests. Lambda is commonly used for backend APIs, automation, file processing, scheduled jobs, and event-driven applications.

## What is AWS Lambda?

AWS Lambda is an event-driven service. A Lambda function contains code that performs a particular task. When an event invokes the function, Lambda passes event data to the configured handler. The handler processes the input and returns a result.

Lambda supports several runtimes, including Python, Node.js, Java, and others. In this practical, Python is used to create and test a function. A simple calculator task is also demonstrated.

## Key Features of AWS Lambda

- **Serverless execution:** No need to create or maintain a server.
- **Automatic scaling:** AWS manages the number of execution environments needed for incoming requests.
- **Event-driven operation:** Functions can be invoked by test events and supported AWS services.
- **Pay-per-use pricing:** Charges generally depend on requests and execution duration, subject to current pricing and free-tier conditions.
- **Multiple runtimes:** Supports a range of programming languages.
- **AWS integration:** Can work with services such as Amazon S3, Amazon API Gateway, Amazon EventBridge, and Amazon DynamoDB.

## Important Components

- **Lambda function:** The resource that contains the code and its configuration.
- **Runtime:** The language environment used to execute the code, such as Python.
- **Handler:** The entry-point function Lambda invokes. For a Python file named `lambda_function.py` and handler function named `lambda_handler`, the handler setting is `lambda_function.lambda_handler`.
- **Event:** The input data passed to the function.
- **Trigger:** A service or event source that invokes the function.
- **Execution role:** An IAM role that grants the function permission to access other AWS resources.
- **Execution environment:** The managed environment in which the function code runs.
- **CloudWatch Logs:** The service commonly used to view Lambda execution logs.

## Working of AWS Lambda

1. Open the AWS Management Console and select the required AWS Region.
2. Open the Lambda service.
3. Create a function and select a runtime.
4. Add or upload the function code.
5. Save and deploy the code.
6. Create a test event containing input data.
7. Invoke the function and review the response.
8. View execution details and logs.
9. If required, configure an integration such as a Function URL or another trigger.

## Advantages of AWS Lambda

- Reduces server administration.
- Automatically scales with incoming requests.
- Supports event-driven application design.
- Integrates with other AWS services.
- Is suitable for short-running automation and backend tasks.
- Helps teams focus on application code rather than server maintenance.

---

## Practical Implementation

### Prerequisites

Before starting the practical, make sure you have:

- An AWS account with permission to use AWS Lambda and view CloudWatch Logs.
- Access to the AWS Management Console.
- A selected AWS Region. Use the same Region throughout this practical.
- Basic knowledge of Python and JSON.

> **Note:** AWS Console labels and layouts may change. The exact options shown can vary by Region, account permissions, and console version.

### Step 1: Open AWS Lambda

1. Open a web browser and visit the AWS Management Console.
2. Sign in using your AWS account.
3. From the console search bar, type **Lambda**.
4. Select **Lambda** from the Services search results.
5. Confirm that the correct AWS Region is selected in the top navigation bar.
6. In the Lambda console, open **Functions** from the left navigation panel.
7. Click **Create function** to begin creating a new function.

**Screenshot 1 – AWS Lambda home page / Create function**

Add your practical screenshot here:

`![AWS Lambda console](Day27_files/01-lambda-console.png)`

### Step 2: Enter the Function Name

1. On the Create function page, select **Author from scratch**.
2. In the **Function name** field, enter a meaningful name, for example `day27-calculator-function`.
3. Use a name that describes the purpose of the function. The name must follow AWS Lambda naming rules.
4. Keep a note of the function name because it will be used when identifying the function in later steps.

**Screenshot 2 – Function name entered**

`![Function name](Day27_files/02-function-name.png)`

### Step 3: Select the Runtime and Create the Function

1. Under **Runtime**, select a supported Python version available in your AWS Region.
2. Keep the architecture at the default setting unless your practical specifically requires a different architecture.
3. Under **Permissions**, select the option to create a new basic Lambda execution role, unless your instructor or environment has provided an existing role.
4. A basic execution role normally allows the function to write logs to CloudWatch. It does not automatically grant permission to access every AWS service.
5. Review the selected settings.
6. Click **Create function**.
7. Wait until AWS displays the function details page.

**Screenshot 3 – Runtime and Create function settings**

`![Runtime settings](Day27_files/03-runtime-create-function.png)`

### Step 4: Open the Code Editor and Add Python Code

1. After the function is created, the function details page opens.
2. Locate the **Code** tab or the Code source section.
3. Open the file shown in the editor, commonly `lambda_function.py`.
4. Locate the default sample code.
5. Replace it with the Python code provided below.
6. Check that the handler function is named `lambda_handler`.
7. Check that the function file name and handler setting match. For `lambda_function.py`, the handler should be `lambda_function.lambda_handler`.

**Python code for a basic calculator**

```python
import json

def lambda_handler(event, context):
    """
    Perform a basic arithmetic operation using values from the event.
    Expected input:
    {
        "num1": 20,
        "num2": 5,
        "operation": "add"
    }
    """

    try:
        num1 = float(event.get("num1", 0))
        num2 = float(event.get("num2", 0))
        operation = str(event.get("operation", "add")).lower()

        if operation == "add":
            result = num1 + num2
        elif operation == "subtract":
            result = num1 - num2
        elif operation == "multiply":
            result = num1 * num2
        elif operation == "divide":
            if num2 == 0:
                raise ValueError("Division by zero is not allowed.")
            result = num1 / num2
        else:
            raise ValueError(
                "Unsupported operation. Use add, subtract, multiply, or divide."
            )

        return {
            "statusCode": 200,
            "body": json.dumps({
                "num1": num1,
                "num2": num2,
                "operation": operation,
                "result": result
            })
        }

    except (TypeError, ValueError) as error:
        return {
            "statusCode": 400,
            "body": json.dumps({"error": str(error)})
        }
```

8. The code reads two numbers and an operation from the event.
9. It performs addition, subtraction, multiplication, or division according to the operation value.
10. It returns the result in JSON format.
11. It also handles invalid operations and division by zero.

**Screenshot 4 – Python code in the Lambda editor**

`![Lambda Python code](Day27_files/04-python-code.png)`

### Step 5: Save and Deploy the Code

1. After entering the code, review the indentation. Python uses indentation to identify code blocks.
2. Click **Deploy** in the Code source section.
3. Wait for the success notification indicating that the code has been updated.
4. Do not run the test until the deployment is complete.
5. If an error appears, check the code syntax and confirm that the handler name is correct.

**Screenshot 5 – Deploy success message**

`![Deploy code](Day27_files/05-deploy-code.png)`

### Step 6: Open the Test Section and Create a Test Event

1. In the Lambda function page, select the **Test** tab or open the test-event controls.
2. Choose **Create new event** if no test event exists.
3. Enter a descriptive event name, for example `CalculatorAddTest`.
4. Keep the event format as JSON.
5. The event data represents the input that will be passed to the Lambda handler.

**Screenshot 6 – Create a new test event**

`![Create test event](Day27_files/06-create-test-event.png)`

### Step 7: Enter the Test Event JSON

1. In the JSON event editor, remove the sample event if it is not required.
2. Enter the following JSON to test addition:

```json
{
  "num1": 20,
  "num2": 5,
  "operation": "add"
}
```

3. Make sure the JSON uses double quotes around property names and string values.
4. Check that commas and braces are correctly placed.
5. Save the test event using the button shown in the console.

**Screenshot 7 – Calculator test event JSON**

`![Test event JSON](Day27_files/07-test-event-json.png)`

### Step 8: Run the Test and Invoke the Function

1. After saving the test event, click **Test** or **Save and test**, depending on the console layout.
2. AWS invokes the Lambda function using the JSON input.
3. Wait for the execution to finish.
4. The console should display an execution result.
5. If the test fails, read the error message and check the function code, handler configuration, and event JSON.
6. To test other operations, change the `operation` value to `subtract`, `multiply`, or `divide`, and provide suitable numbers.

**Screenshot 8 – Test execution**

`![Lambda test execution](Day27_files/08-test-execution.png)`

### Step 9: Check the Execution Result

1. Review the **Execution result** section.
2. Check whether the status indicates a successful execution.
3. Expand the response details if necessary.
4. For the sample addition event, the expected result is `25`.
5. Confirm that the response body contains the input values, operation, and calculated result.
6. Record the result in your practical notes.

Example response body:

```json
{
  "num1": 20.0,
  "num2": 5.0,
  "operation": "add",
  "result": 25.0
}
```

**Screenshot 9 – Successful execution result**

`![Execution result](Day27_files/09-execution-result.png)`

### Step 10: View Monitoring and CloudWatch Logs

1. Open the **Monitor** tab on the Lambda function page.
2. Review the available monitoring information, such as invocation count, duration, and error count.
3. Select **View CloudWatch logs** or the equivalent link.
4. The CloudWatch Logs page opens in a new console view.
5. Open the log group associated with the Lambda function. It commonly follows the format `/aws/lambda/function-name`.
6. Open the latest log stream.
7. Review the log entries for the invocation, including the start, end, and report records.
8. If the function uses `print()` statements, their output can also appear in the log stream.
9. If logs are not visible, check that the Lambda execution role has the required CloudWatch Logs permissions and allow a short time for logs to appear.

**Screenshot 10 – Monitor tab / CloudWatch log stream**

`![CloudWatch logs](Day27_files/10-cloudwatch-logs.png)`

### Step 11: Open Function URL Configuration

A Lambda Function URL provides an HTTPS endpoint that can invoke a Lambda function directly.

1. Return to the Lambda function details page.
2. Open the **Configuration** tab.
3. Find **Function URL** in the left-side configuration menu.
4. Click **Create function URL** if a URL has not already been configured.
5. If a Function URL already exists and you need to change its settings, select **Edit**.
6. Review the authentication and other available settings before saving.

**Screenshot 11 – Function URL configuration**

`![Function URL configuration](Day27_files/11-function-url-configuration.png)`

### Step 12: Configure the Function URL Authentication

1. In the Function URL configuration screen, locate **Auth type**.
2. Choose the authentication option required for your practical.
3. The `NONE` option allows requests without AWS IAM authentication. This makes the endpoint publicly accessible to anyone who has the URL.
4. Use `NONE` only for a controlled demonstration with non-sensitive code and data, and only if public access is permitted by your instructor or organization.
5. For a real application, prefer `AWS_IAM` or another protected architecture where appropriate.
6. Review the settings and acknowledge any public-access warning only if you intentionally want an unauthenticated endpoint.
7. Save the configuration.

**Important security note:** A public Function URL can be called by anyone who obtains it. Do not expose confidential data, credentials, or sensitive operations through an unauthenticated URL. Remove the Function URL or change its authentication settings when it is no longer required.

**Screenshot 12 – Function URL authentication setting**

`![Function URL authentication](Day27_files/12-function-url-auth.png)`

### Step 13: Copy and Verify the Function URL

1. After the Function URL is created, return to the Function URL section.
2. Copy the generated HTTPS endpoint.
3. Keep the URL private if it is configured with `NONE`, because anyone with the URL may be able to invoke the function.
4. Open the URL in a browser or use an HTTP client to send a request.
5. The calculator code above expects a JSON event. For an HTTP Function URL, the request body is normally placed inside the `body` field of the Lambda event.
6. Therefore, the basic calculator code in Step 4 is intended for console test events. To use the Function URL as an HTTP calculator, update the handler to parse the HTTP request body as shown below, then click **Deploy**.

**Optional HTTP Function URL handler**

```python
import json

def lambda_handler(event, context):
    try:
        body = event.get("body") or "{}"

        if event.get("isBase64Encoded"):
            import base64
            body = base64.b64decode(body).decode("utf-8")

        data = json.loads(body) if isinstance(body, str) else body

        num1 = float(data.get("num1", 0))
        num2 = float(data.get("num2", 0))
        operation = str(data.get("operation", "add")).lower()

        if operation == "add":
            result = num1 + num2
        elif operation == "subtract":
            result = num1 - num2
        elif operation == "multiply":
            result = num1 * num2
        elif operation == "divide":
            if num2 == 0:
                raise ValueError("Division by zero is not allowed.")
            result = num1 / num2
        else:
            raise ValueError("Use add, subtract, multiply, or divide.")

        return {
            "statusCode": 200,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps({"result": result, "operation": operation})
        }

    except (ValueError, TypeError, json.JSONDecodeError) as error:
        return {
            "statusCode": 400,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps({"error": str(error)})
        }
```

7. Send a POST request with a JSON body such as:

```json
{
  "num1": 20,
  "num2": 5,
  "operation": "multiply"
}
```

8. The expected response is a JSON result containing `100.0`.
9. If you use a browser address bar, it normally sends a GET request and does not provide this JSON POST body. Use an HTTP client or a suitable test tool to send the POST request.

**Screenshot 13 – Generated Function URL and request/response**

`![Function URL test](Day27_files/13-function-url-test.png)`

### Step 14: Perform the Basic Calculator Task

The practical task is to create and execute a Lambda function that performs basic arithmetic calculations.

1. Open the Lambda function and select the Code section.
2. Confirm that the calculator code is present.
3. Click **Deploy** after making any changes.
4. Open the Test section.
5. Create or select a test event.
6. Enter two numbers and choose an operation.
7. Save and run the test.
8. Check the execution result and verify the calculation.

Use these sample test cases:

| Test | Number 1 | Number 2 | Operation | Expected result |
|---|---:|---:|---|---:|
| 1 | 20 | 5 | `add` | 25 |
| 2 | 20 | 5 | `subtract` | 15 |
| 3 | 20 | 5 | `multiply` | 100 |
| 4 | 20 | 5 | `divide` | 4 |

9. For each test, update the JSON event and run the function again.
10. Also test division by zero or an unsupported operation to observe the error-handling response.
11. Verify that the function returns the correct result for each valid operation.

**Screenshot 14 – Calculator code and test cases**

`![Calculator implementation](Day27_files/14-calculator-implementation.png)`

**Screenshot 15 – Calculator output / final result**

`![Calculator output](Day27_files/15-calculator-output.png)`

---

## Verification Checklist

- [ ] Opened AWS Lambda in the correct Region.
- [ ] Created a Lambda function successfully.
- [ ] Selected a Python runtime.
- [ ] Added the Python calculator code.
- [ ] Saved and deployed the code.
- [ ] Created a JSON test event.
- [ ] Invoked the function successfully.
- [ ] Verified the calculation output.
- [ ] Viewed monitoring information and CloudWatch logs.
- [ ] Configured and tested a Function URL, if required.
- [ ] Reviewed Function URL authentication and public-access risks.

## Security Best Practices

- Follow the principle of least privilege when assigning permissions to the Lambda execution role.
- Do not place AWS access keys, passwords, tokens, or other secrets directly in source code.
- Avoid using unauthenticated Function URLs for sensitive operations.
- Validate and handle event input because events may contain unexpected values.
- Review CloudWatch logs and avoid writing sensitive information to logs.
- Monitor invocations, errors, and execution duration.
- Delete unused test resources and remove public endpoints when the practical is complete.

## Conclusion

AWS Lambda is a serverless compute service that executes code in response to events without requiring users to manage servers. In this practical, a Python Lambda function was created, deployed, and tested using JSON input. The execution result and CloudWatch logs were reviewed, and Function URL configuration was explored. A basic calculator task demonstrated how Lambda can process input and return results. This practical provided an introduction to serverless computing and event-driven application development on AWS.

---

## Practical Screenshot Folder

Save your screenshots in the `Day27_files` folder using the filenames referenced in this README. You can use PNG or JPG files; if you choose different filenames, update the corresponding image paths in this document.

Suggested folder structure:

```text
day-27-aws-lambda/
├── README.md
└── Day27_files/
    ├── 01-lambda-console.png
    ├── 02-function-name.png
    ├── 03-runtime-create-function.png
    ├── 04-python-code.png
    ├── 05-deploy-code.png
    ├── 06-create-test-event.png
    ├── 07-test-event-json.png
    ├── 08-test-execution.png
    ├── 09-execution-result.png
    ├── 10-cloudwatch-logs.png
    ├── 11-function-url-configuration.png
    ├── 12-function-url-auth.png
    ├── 13-function-url-test.png
    ├── 14-calculator-implementation.png
    └── 15-calculator-output.png
```

*Add your own practical screenshots manually. The image paths above are placeholders and the ZIP does not contain screenshots.*
