# Manual API Testing Project

This repository contains a Postman collection for testing the ReqRes public API (https://reqres.in). The collection includes various test scenarios to validate REST API functionalities.

## Project Structure

- `Manual API Testing.postman_collection.json` - Main Postman collection containing all API test scenarios
- `ReqRes Env.postman_environment.json` - Environment configuration for the API tests

## Features Tested

The collection includes test scenarios for:

1. User Management

   - List users with pagination
   - Get single user details
   - User not found scenarios
   - And more user-related endpoints

2. Authentication Flows

   - API authentication testing
   - Token management

3. Request/Response Validation
   - Status code verification
   - Response data structure validation
   - Data type checking

## Environment Setup

The project uses the following environment variables:

- `base_url`: https://reqres.in
- `auth_token`: For authentication purposes (when needed)

## How to Use

1. Import both the collection and environment files into Postman
2. Select the "ReqRes Env" environment in Postman
3. Run the collection to execute all test scenarios

## Test Coverage

The test collection includes various test assertions to verify:

- HTTP Status codes
- Response data structure
- Array validations
- Data consistency
- Error scenarios

## Tools Used

- Postman 
- ReqRes public API
- Postman test scripts (JavaScript)
