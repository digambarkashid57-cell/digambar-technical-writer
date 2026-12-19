+++
title = "REST API Developer Guide Using Postman (Sample)"
description = "Configure Postman, execute REST API requests, validate responses, and troubleshoot common HTTP errors."
draft = false
ShowToc = true
TocOpen = true

ShowReadingTime = false
+++

**Author:** Digambar Kashid  
**Document version:** 1.0  
**Audience:** Developers, QA engineers, and API consumers  
**Document type:** Developer guide and API reference

> **Disclaimer:** This portfolio sample uses JSONPlaceholder, a public mock REST API. All write operations are simulated and do not persist. Response examples are illustrative, and the automated tests have not been executed against the live API. No confidential information or production credentials are included.

## 1\. Introduction

This guide explains how to configure Postman, interact with a REST API, and validate HTTP responses. You will use the posts resource to practice create, read, update, and delete (CRUD) operations.

By the end of this guide, you can:

* Import and configure a Postman collection and environment.
* Send GET, POST, PUT, PATCH, and DELETE requests.
* Configure path parameters, query parameters, headers, and JSON bodies.
* Run automated response validation and interpret results.
* Troubleshoot common HTTP and configuration errors.

## 2\. API architecture

The diagram illustrates how Postman exchanges requests and responses with the mock API. It is a conceptual view, not a verified implementation diagram.

{{< figure src="/digambar-technical-writer/images/postman-api-architecture.svg" alt="REST API request and response architecture" caption="Figure 1: REST API request and response architecture" align="center" >}}

*Figure 1: REST API request and response architecture.*

Postman resolves variables and prepares the HTTP request. JSONPlaceholder processes it against mock resources and returns an HTTP status code and, where applicable, a JSON body.

## 3\. Prerequisites

|Requirement|Description|
|-|-|
|Postman desktop application|Install from the [official website](https://www.postman.com/downloads/).|
|Internet connection|Required to access JSONPlaceholder.|
|Workspace|Use an existing or new Postman workspace.|
|Basic REST and JSON knowledge|Understand HTTP methods, URLs, and JSON objects.|

A Postman account may be required for workspace or cloud features. No API account or API key is required for JSONPlaceholder.

## 4\. API reference

**Base URL:** `https://jsonplaceholder.typicode.com`

**Authentication:** None for this public mock API.

### 4.1 Endpoints

|Method|Endpoint|Operation|Expected status|
|-|-|-|-|
|GET|`/posts`|List posts|200 OK|
|GET|`/posts/{id}`|Retrieve one post|200 OK|
|GET|`/posts?userId={userId}`|Filter posts by user|200 OK|
|POST|`/posts`|Simulate post creation|201 Created|
|PUT|`/posts/{id}`|Simulate full replacement|200 OK|
|PATCH|`/posts/{id}`|Simulate partial update|200 OK|
|DELETE|`/posts/{id}`|Simulate deletion|200 OK|

### 4.2 Request headers

|Header|Value|Usage|
|-|-|-|
|Accept|application/json|All requests|
|Content-Type|application/json|POST, PUT, PATCH|

### 4.3 Resource fields

|Field|Type|Description|
|-|-|-|
|`id`|Integer|Identifier of a post; returned on creation.|
|`userId`|Integer|Identifier of the associated user.|
|`title`|String|Post title.|
|`body`|String|Post content.|

The examples use these fields as a sample resource contract. The mock service does not enforce a complete production validation schema.

## 5\. Configure Postman

### 5.1 Download and import the sample files

* [Sample\_REST\_API\_Collection.postman\_collection.json](/digambar-technical-writer/files/Sample_REST_API_Collection.postman_collection.json)
* [Sample\_API\_Environment.postman\_environment.json](/digambar-technical-writer/files/Sample_API_Environment.postman_environment.json)
1. Open Postman and select a workspace.
2. Select **Import** (or **Use resources or import**, depending on your version).
3. Select both downloaded JSON files and confirm the import.
4. In **Collections**, open **Sample REST API Collection**.
5. Select **Sample API Environment** from the environment selector.

The collection uses v2.1 format and includes seven requests with automated tests.

### 5.2 Verify environment variables

Open the imported environment and verify these values.

|Variable|Value|Purpose|
|-|-|-|
|`base\_url`|`https://jsonplaceholder.typicode.com`|API base URL|
|`post\_id`|`1`|Existing post identifier|
|`user\_id`|`1`|User identifier for filtering and request bodies|

Collection-level defaults include the same public values, so the collection also works without selecting the environment. Environment values take precedence when selected. Keep the IDs set to existing mock resources.

### 5.3 Create requests manually (optional)

1. Create a collection named **Sample REST API Collection** if you did not import it.
2. Add a request and give it a descriptive name.
3. Select the HTTP method and enter the request URL.
4. For POST, PUT, and PATCH, select **Body > raw > JSON** and enter the body.
5. Check the headers and select **Send**.
6. Inspect the status, response body, and test results.

## 6\. Retrieve posts (GET)

### 6.1 List all posts

**Request**

```http
GET {{base\_url}}/posts
Accept: application/json
```

1. Open **List posts**.
2. Select **Send**.
3. Verify that the status is `200 OK` and the response is a JSON array of post objects.

### 6.2 Retrieve a post by ID

**Request**

```http
GET {{base\_url}}/posts/{{post\_id}}
Accept: application/json
```

|Path parameter|Type|Required|Description|
|-|-|-|-|
|`id`|Integer|Yes|Unique post ID; resolved from `post\_id`.|

1. Open **Get post by ID**.
2. Select **Send**.
3. Verify that the status is `200 OK` and the returned ID matches `post\_id`.

**Illustrative response** (title and body abbreviated):

```json
{
  "userId": 1,
  "id": 1,
  "title": "Example post title",
  "body": "Example post content"
}
```

### 6.3 Filter posts by user

**Request**

```http
GET {{base\_url}}/posts?userId={{user\_id}}
Accept: application/json
```

|Query parameter|Type|Required|Description|
|-|-|-|-|
|`userId`|Integer|Yes for filtering|Return posts associated with this user.|

1. Open **Filter posts by user**.
2. On the **Params** tab, verify `userId` is set to `{{user\_id}}`.
3. Select **Send**.
4. Verify the status is `200 OK` and every returned post belongs to the selected user.

## 7\. Create a post (POST)

Simulates creation of a new post.

**Request**

```http
POST {{base\_url}}/posts
Content-Type: application/json
Accept: application/json
```

**Request body**

```json
{
  "title": "Developer Onboarding",
  "body": "Sample API documentation using Postman.",
  "userId": {{user\_id}}
}
```

The variable is substituted with the numeric value before Postman sends the JSON.

1. Open **Create post**.
2. Review the JSON body and select **Send**.
3. Verify the status is `201 Created`.

**Illustrative expected response** with the default environment:

```json
{
  "title": "Developer Onboarding",
  "body": "Sample API documentation using Postman.",
  "userId": 1,
  "id": 101
}
```

> The returned ID is simulated. Do not use it for subsequent update or delete requests; those requests target the existing resource specified by `post\_id`.

## 8\. Replace a post (PUT)

Simulates replacing the entire post representation.

**Request**

```http
PUT {{base\_url}}/posts/{{post\_id}}
Content-Type: application/json
Accept: application/json
```

**Request body**

```json
{
  "id": {{post\_id}},
  "title": "Updated Developer Guide",
  "body": "Updated technical documentation.",
  "userId": {{user\_id}}
}
```

1. Open **Replace post**.
2. Review the complete body and select **Send**.
3. Verify the status is `200 OK` and the response contains the submitted fields.

**Illustrative expected response**

```json
{
  "id": 1,
  "title": "Updated Developer Guide",
  "body": "Updated technical documentation.",
  "userId": 1
}
```

## 9\. Partially update a post (PATCH)

Simulates changing only the supplied fields.

**Request**

```http
PATCH {{base\_url}}/posts/{{post\_id}}
Content-Type: application/json
Accept: application/json
```

**Request body**

```json
{
  "title": "Updated API Developer Guide"
}
```

1. Open **Patch post title**.
2. Select **Send**.
3. Verify the status is `200 OK` and the returned title matches the submitted value.

**Illustrative expected response** (unchanged body abbreviated):

```json
{
  "userId": 1,
  "id": 1,
  "title": "Updated API Developer Guide",
  "body": "Existing post content"
}
```

PUT supplies the entire representation; PATCH supplies only the fields to change.

## 10\. Delete a post (DELETE)

Simulates deletion of an existing post.

**Request**

```http
DELETE {{base\_url}}/posts/{{post\_id}}
Accept: application/json
```

1. Open **Delete post**.
2. Select **Send**.
3. Verify the status is `200 OK`.

**Illustrative expected response**

```json
{}
```

> JSONPlaceholder does not persist deletions. Retrieving the same post afterward can still return the original resource.

## 11\. Configure authentication for a secured API (optional)

The included collection uses **No Auth**. The following is a hypothetical example for a different, secured service; do not send a real access token to JSONPlaceholder.

1. Open a request for your authorized secured API.
2. Select **Authorization > Bearer Token**.
3. Reference a securely stored token variable approved for that service.
4. Send the request only to the verified service URL.

The resulting header has this form:

```http
Authorization: Bearer <access\_token>
```

Never publish real credentials in a repository, screenshots, or exported collection or environment files.

## 12\. Automated API validation

The imported collection contains JavaScript post-response tests for each request. To review a script, open the request and select **Scripts > Post-response**.

Example for verifying a GET request:

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("ID matches the requested post", function () {
    const data = pm.response.json();
    pm.expect(data.id).to.eql(Number(pm.variables.get("post\_id")));
});
```

### 12.1 Test coverage

|Request|Expected status|Additional validations|
|-|-|-|
|List posts|200|Nonempty array, post field types|
|Get post by ID|200|Matching ID, post field types|
|Filter posts by user|200|Nonempty array, matching user IDs|
|Create post|201|Numeric ID, echoed request fields|
|Replace post|200|ID and all submitted fields|
|Patch post title|200|Matching ID, title, remaining field types|
|Delete post|200|Empty JSON object|

A collection-level test also checks the response Content-Type for JSON. No strict response-time limit is imposed because public service and network latency vary.

### 12.2 Run the collection

1. Select **Sample REST API Collection**.
2. Select **Run** to open the collection runner.
3. Select **Sample API Environment** and one iteration.
4. Include all seven requests and start the run.
5. Review each request's response status, test results, and duration.

**Expected result:** All assertions pass if the mock API responds as documented with the default variables. The tests are independent and do not rely on persisted writes.

**Verification status:** These tests were prepared for this sample but have not been run against the live service. No observed pass rate or response time is claimed. After running them, capture your actual results for the portfolio.

## 13\. HTTP status codes

|Status|Meaning|Recommended action|
|-|-|-|
|200 OK|Request succeeded.|Inspect response content.|
|201 Created|Creation succeeded.|Inspect returned ID.|
|400 Bad Request|Invalid request.|Check body and parameters.|
|401 Unauthorized|Authentication is missing or invalid.|Check credentials for a secured API.|
|403 Forbidden|Access is not permitted.|Check permissions.|
|404 Not Found|Resource or endpoint is unavailable.|Verify the path and ID.|
|429 Too Many Requests|Request rate is too high.|Follow retry guidance, including Retry-After if present.|
|500 Internal Server Error|Server encountered an error.|Review service status and contact support if needed.|
|503 Service Unavailable|Service is temporarily unavailable.|Retry according to service policy.|

These codes are general reference information. JSONPlaceholder does not necessarily simulate every error above.

## 14\. Troubleshooting

|Issue|Possible cause|Resolution|
|-|-|-|
|Variable appears unresolved|Missing or incorrect environment.|Select the imported environment or check collection defaults.|
|Request cannot connect|Network, proxy, or service connectivity issue.|Verify HTTPS access to the base URL.|
|404 response|Invalid URL or post ID.|Verify the endpoint and use an existing post ID.|
|Invalid request body|Incorrect JSON or unresolved numeric variable.|Review the raw JSON and variable values.|
|Test fails|Different response, wrong variables, or service error.|Inspect the response and Postman Console before retrying.|
|New or updated data is not visible|Mock writes do not persist.|Use the returned response as the simulated result.|

## 15\. Export the collection

1. Open the collection's options menu.
2. Select **Export**.
3. Choose Collection v2.1 if prompted.
4. Save the JSON file and review it for confidential data before sharing.

To share environment settings, use the environment's export option. Include only public sample values.

## 16\. Glossary

|Term|Definition|
|-|-|
|API|Application Programming Interface|
|REST|Representational State Transfer|
|CRUD|Create, Read, Update, and Delete|
|HTTP|Hypertext Transfer Protocol|
|JSON|JavaScript Object Notation|
|Endpoint|Address of an API resource or operation|
|Collection|Group of related Postman requests|
|Environment|Named set of variables for request execution|

## 17\. References

* [JSONPlaceholder guide](https://jsonplaceholder.typicode.com/guide/)
* [Postman: Import data](https://learning.postman.com/docs/getting-started/importing-and-exporting/importing-data/)
* [Postman: Write response tests](https://learning.postman.com/docs/tests-and-scripts/write-scripts/test-scripts/)
* [Postman: Export data](https://learning.postman.com/docs/getting-started/importing-and-exporting/exporting-data/)
* [MDN: HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

