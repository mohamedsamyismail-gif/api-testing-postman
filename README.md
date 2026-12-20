# API Testing with Postman

A small Postman collection I use to practise API testing. It runs against [JSONPlaceholder](https://jsonplaceholder.typicode.com), a free fake REST API, so anyone can import it and run it with no setup or account.

## What's covered

| Type | Requests |
|---|---|
| Read (GET) | all posts, single post, filter by `userId`, nested comments, single user |
| Create (POST) | new post, checks for `201` and the returned id |
| Update (PUT, PATCH) | full and partial update |
| Delete (DELETE) | delete a post |
| Negative | unknown post id (`404`), unknown path (`404`) |

Each request has its own test script. The checks look at:

- status codes
- the Content-Type header
- response structure (required fields)
- data values (ids, titles, email format)
- response time (under 2 seconds)

## How to run it

**In Postman**
1. Import `JSONPlaceholder-API-Tests.postman_collection.json`.
2. Open the collection and click **Run**.
3. Check the Test Results tab.

**From the command line with Newman (free)**
```
npm install -g newman
newman run JSONPlaceholder-API-Tests.postman_collection.json
```

The base URL is a collection variable called `baseUrl`, so you can point the same tests at another environment by changing one value.

## Things worth knowing

- JSONPlaceholder fakes writes. A `POST` returns a `201` and a new id, but nothing is really saved, so a later `GET` won't find it. The tests check the response only.
- A real API would need more: authentication tests, validation of bad input, and checks that data actually persisted.

## Ideas for next steps

- Add a pre-request script that builds test data
- Chain requests by saving ids to variables
- Run the collection in CI on every push
