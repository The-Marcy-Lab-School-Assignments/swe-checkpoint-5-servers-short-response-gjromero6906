# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

**Your Answer:**

A server is a computer or program that receives a _request_ and sends a response back. We usually start from the client side—a webpage in a browser—that sends a _request_. The most common _request_ is a GET _request_ with its endpoints (e.g., GET /, GET /about, GET /api/data, etc.).

```
HTTP request        |  Order Request(for a bakery)
                    |
Method: GET         |  Method: client wants to see menu
URL:/api/data       |  URl: /menu
headers:{...}       |  header:{...}
body: {send if      |  body:{if custom order or correct/add
      method is     |       to existing order ex flavor
      POST OR PATCH}|       change or add writing to cake}
```

Then, the _server_ receives the _request_ and handles it to retrieve the desired data, sending back a corresponding status code with the data if successful (e.g., `status code 200 `with the data), or an error status code stating where it failed (e.g., `status code 404: resource not found`).

Example:

```
HTTP Response       |  Order Response(for a bakery)
                    |
Status: 200 OK      |  Status: found Menu
headers:{metadata   |  header:{...}
about the response} |
body: {the data     |  body:{}
       being sent   |
       back (JSON,  |
       HTML, etc.)} |
```

## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

**Your Answer:**

In Express, **middleware** are functions that run during the request-response cycle before the final response is sent. They can modify the `req` or `res` object, perform logging, authentication, or validation, and then call `next()` to pass control to the next **middleware** or controller. **Controllers** are responsible for handling the core business logic of an endpoint and sending the final response back to the client. **middleware** and controllers work together in sequence: **middleware** processes or filters the request first, and once everything is validated or prepared, the controller generates and sends the response

## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

**Your Answer:**
Making requests to a third-party `API` such as Giphy directly from frontend `JavaScript` is unsafe because the `API key` becomes visible in the browser. Anyone can open the Developer Tools network tab and see the request containing the key. A malicious user could copy that key and use it in their own application or scripts. If the `API` has rate limits or costs money per request, this could lead to exceeding usage limits or generating unexpected charges. This is why sensitive credentials should never be stored in client-side code.

The _proxy server_ strategy uses a backend _server_ as a middleman between the frontend application and a third-party `API`. Instead of the browser sending requests directly to the API, the frontend sends requests to the _server_. The _server_ then makes the request to the `API` using the secret `API key` and returns the data to the client. Because the key is stored on the _server_, it is never exposed in the browser. This approach allows the application to securely use APIs that require authentication.

An environment variable is a configuration value stored outside of the application’s source code that can be accessed using process .env in a Node.js _server_. `API keys` and other sensitive data are stored in a .env file so they are not written directly in the source code. The .gitignore file prevents the .env file from being uploaded to GitHub, which protects the credentials from being publicly exposed. If the .env file were accidentally committed, anyone could view the `API keys` and potentially misuse them. This could lead to security issues, rate limit abuse, or unexpected costs.

## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

**Your Answer:**
First, I would check my endpoints to make sure I have something like `app.patch('/api/bookmarks/:id', updateBookMarks)`. If the endpoint doesn't exist, it will end up invoking `app.use(serve404)`, which captures all unhandled requests.

If that does exist, I would then move into the controller,in this case, `updateBookMarks`,because if a bookmark with the `ID` of 1 does not exist, it would be handled there, triggering the `404 status code`. However, if we never send a message and just change the status code, our error could be coming from there. To fix this, we should send a message like `return res.status(404).send({ message: 'No bookmark with the id ${id}' });`.

Once we’ve checked that and still get the `404 error`, we should check the bookmark model, making sure it is only accepting data as intended and not request objects. If it is receiving objects rather than data, then we aren’t handling it correctly in our controller and may have forgotten to add something like this:

```js
const { bookmarkName } = req.body;
if (!bookmarkName) {
  return res.status(400).send({ message: "Invalid Name" });
}
```

This will still result in an error, but now we know it was due to a bad request body rather than improper handling inside our program.
