## Explanation of Test Scripts in Postman:

As part of showcasing my work, I have formulated two test scripts to demonstrate different scenarios.

For more details please see screenshot attached [(Postman Screenshot)](https://drive.google.com/file/d/1Wc1R6zhR1E6tbFPE1z51kjbZylKWpRSF/view?usp=sharing)

**1. Successful Response Test (PASS Result):**

In this script, I validate that the response from the server returns a status code of 200, indicating a successful request. The expected result is a well-formed JSON response with appropriate data. This test passes to demonstrate a successful API interaction.

`pm.test("Response status code is 200", function () {`
    `pm.response.to.have.status(200);`
`});`

**2. Invalid Response Test (FAIL Result):**

For this script, I intentionally test an scenario where the response body does not conform to the expected JSON format. The response contains a raw JavaScript code snippet that begins with a function, deviating from the standard JSON structure. This test fails to highlight an instance where the API response does not meet the required format.

`pm.test("Response body contains valid JSON", function () {`
    `var jsonData = pm.response.json();`
    `pm.expect(jsonData.value).to.eql(100);`
`});`


These test scripts and their respective outcomes serve as a testament to my testing proficiency and attention to detail. By including both successful and unsuccessful scenarios, I demonstrate my ability to thoroughly assess API responses and identify deviations from the expected behavior.