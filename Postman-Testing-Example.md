## PokeAPI - Postman API Testing Collection

Postman collection built against the public [PokeAPI](https://pokeapi.co/) to demonstrate API testing practices beyond a basic happy path check.

### What it covers

**Main resource (`/pokemon`)**
- Happy path by name and by id, with cross validation that both return the same resource
- Field and data type validation on the response (`id`, `name`, `types`, `abilities`, `stats`, `sprites`)
- Pagination: page size, `next`/`previous`, and confirming page 2 does not repeat page 1 results
- Negative cases: invalid name and out of range id (expecting 404, not a 500 or a malformed 200)
- Formal JSON Schema validation as an extra layer on top of the field by field checks

**Related resources**
- `/type/{name}`: a relational endpoint (a type lists the Pokemon that have it)
- `/ability/{id}`: a simple endpoint, for contrast with `/pokemon`

**Practices it demonstrates**
- Status code, headers, and response time assertions
- Chaining collection variables between requests (`pm.collectionVariables`)
- Negative testing, not just happy path
- JSON Schema validation with `pm.response.to.have.jsonSchema()`

### How to run it

1. Download [PokeAPI_QA_Testing_Collection.postman_collection.json](https://github.com/YesicaLuc/qaportfolio/blob/main/postman/PokeAPI_QA_Testing_Collection.postman_collection.json) and import it into Postman.
2. Open the Collection Runner and run the whole collection. No extra environment variables are needed, `baseUrl` is already set on the collection.
3. Export or capture the Runner result (all tests green) as evidence.

---

## Explanation of Test Scripts in Postman

As part of showcasing my work, I have formulated two test scripts to demonstrate different scenarios.

For more details please see screenshot attached [(Postman Screenshot)](https://drive.google.com/file/d/1Wc1R6zhR1E6tbFPE1z51kjbZylKWpRSF/view?usp=sharing)

**1. Successful Response Test (PASS Result):**

In this script, I validate that the response from the server returns a status code of 200, indicating a successful request. The expected result is a well-formed JSON response with appropriate data. This test passes to demonstrate a successful API interaction.

`pm.test("Response status code is 200", function () {` `pm.response.to.have.status(200);` `});`

**2. Invalid Response Test (FAIL Result):**

For this script, I intentionally test an scenario where the response body does not conform to the expected JSON format. The response contains a raw JavaScript code snippet that begins with a function, deviating from the standard JSON structure. This test fails to highlight an instance where the API response does not meet the required format.

`pm.test("Response body contains valid JSON", function () {` `var jsonData = pm.response.json();` `pm.expect(jsonData.value).to.eql(100);` `});`

These test scripts and their respective outcomes serve as a testament to my testing proficiency and attention to detail. By including both successful and unsuccessful scenarios, I demonstrate my ability to thoroughly assess API responses and identify deviations from the expected behavior.