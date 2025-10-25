# Petstore API Testing Project

This project contains API testing scripts and related documentation for the Swagger Petstore API. The tests cover key functionalities for Pet, User, and Store operations using Postman.

---

## Project Overview

The Petstore API is a sample RESTful service providing endpoints to manage Pets, Users, and Store orders. This project includes a Postman collection to automate testing of:

- **Pet API**: Add, update, get by ID, and delete pets.
- **User API**: Create user, login, logout, get user by username.
- **Store API**: Place an order and get order by ID.

---

## Prerequisites

- [Postman](https://www.postman.com/downloads/) installed on your machine.
- Internet connection to reach the API playground at [https://petstore.swagger.io](https://petstore.swagger.io).

---

## How to Use

1. Import the provided Postman collection JSON file into Postman.
2. Review the individual requests for Pets, Users, and Store.
3. Execute requests in Postman to test API endpoints.
4. Observe the response codes and returned data to verify correct API behavior.

---

## Endpoints Tested

| Resource | Operations                                 |
|----------|--------------------------------------------|
| Pet      | Add new pet, update pet, get pet by ID, delete pet |
| User     | Create user, login, logout, get user by username   |
| Store    | Place order, get order by ID                      |

---

## Authentication

Some endpoints require either an API key or OAuth for authorization. The API key value used for testing is: `special-key`.

---

## Findings Summary

- All Pet endpoints responded correctly to create, update, retrieve, and delete operations.
- User endpoints supported user creation, login/logout workflows, and retrieval by username.
- Store endpoints allowed order placement and data retrieval.
- Error handling was proper for invalid inputs and incorrect IDs.

---

## Author

Akib Mahmud

---

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](http://www.apache.org/licenses/LICENSE-2.0.html) file for details.
