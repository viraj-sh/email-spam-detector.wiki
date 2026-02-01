# API Access

Once the backend is running, the API can be accessed at:

-   **API Base URL:** `/api/v1`
-   **Swagger UI / API Docs:** `/docs`
-   **OpenAPI Spec:** `/openapi.json`

------------------------------------------------------------------------

# Endpoints Overview

## 1. System

-   **GET `/api/v1/`** -- Root endpoint with basic API information
-   **GET `/api/v1/health`** -- Health check endpoint

------------------------------------------------------------------------

## 2. Prediction

-   **POST `/api/v1/predict`** -- Predicts spam labels for one or more
    emails

    **Request Body**

    | Field        | Type            | Required | Description                     |
    |-------------|-----------------|----------|---------------------------------|
    | email_texts | array[string]   | Yes      | List of email texts to classify |

---

# Response Format

All endpoints return a standard JSON structure:

| Field       | Type          | Description                                  |
|------------|---------------|----------------------------------------------|
| success     | boolean       | Indicates whether the request was successful |
| data        | object / null | Response payload (null if an error occurs)   |
| error       | string / null | Error message (null if the request succeeds) |
| status_code | integer       | HTTP status code                             |

