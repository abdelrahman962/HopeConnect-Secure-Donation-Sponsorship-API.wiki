Okay, let's document the API endpoints specifically related to user management :

### /api/users Endpoint

This endpoint provides functionalities for user registration, email verification, login, retrieving user profile, and updating user profile.

  * **POST /api/users/register** - Register new user account
      * **Request Body:**
        ```json
        {
          "first_name": "String (Required)",
          "last_name": "String (Required)",
          "email": "String (Required, valid email format)",
          "password": "String (Required, minimum 6 characters)",
          "phone_number": "String (Optional, maximum 15 characters)",
          "role": "String (Optional, allowed values: 'admin', 'donor', 'sponsor', 'volunteer', defaults to 'volunteer')"
        }
        ```
      * **Responses:**
          * `201 Created`:
            ```json
            {
              "message": "User registered successfully. Please check your email to verify your account."
            }
            ```
          * `400 Bad Request`:
            ```json
            {
              "errors": [
                {
                  "msg": "First name is required",
                  "param": "first_name",
                  "location": "body"
                },
                // ... other validation errors
              ]
            }
            ```
            or
            ```json
            {
              "message": "Invalid role. Allowed roles: admin, donor, sponsor, volunteer"
            }
            ```
          * `409 Conflict`:
            ```json
            {
              "message": "User already exists"
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "Server error while checking user."
            }
            ```
            or
            ```json
            {
              "message": "Error creating user"
            }
            ```
  * **POST /api/users/verify-email** - Verify user email using the verification code sent
      * **Request Body:**
        ```json
        {
          "email": "String (Required, valid email format)",
          "verification_code": "String (Required)"
        }
        ```
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "message": "Email verified successfully!"
            }
            ```
          * `400 Bad Request`:
            ```json
            {
              "error": "Invalid verification code"
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "Server error during verification"
            }
            ```
  * **POST /api/users/login** - User login to get an authentication token
      * **Request Body:**
        ```json
        {
          "email": "String (Required, valid email format)",
          "password": "String (Required)"
        }
        ```
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "token": "<your_generated_jwt_token>"
            }
            ```
          * `400 Bad Request`:
            ```json
            {
              "errors": [
                {
                  "msg": "Valid email is required",
                  "param": "email",
                  "location": "body"
                },
                {
                  "msg": "Password is required",
                  "param": "password",
                  "location": "body"
                }
              ]
            }
            ```
            or
            ```json
            {
              "message": "Invalid credentials"
            }
            ```
          * `403 Forbidden`:
            ```json
            {
              "message": "User is not verified."
            }
            ```
          * `404 Not Found`:
            ```json
            {
              "message": "User not found"
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "Server error while finding user."
            }
            ```
  * **GET /api/users/profile** - Get the authenticated user's profile (Requires Bearer Token)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Responses:**
          * `200 OK` (for non-donor):
            ```json
            {
              "first_name": "String",
              "last_name": "String",
              "email": "String",
              "phone_number": "String (Optional)",
              "role": "String",
              "userId": "Number"
            }
            ```
          * `200 OK` (for donor, includes donation history):
            ```json
            {
              "first_name": "String",
              "last_name": "String",
              "email": "String",
              "phone_number": "String (Optional)",
              "role": "donor",
              "userId": "Number",
              "donations": [
                {
                  "donation_id": "Number",
                  "user_id": "Number",
                  "amount": "Number",
                  "currency": "String",
                  "donation_date": "String (ISO 8601 format)",
                  "payment_method": "String",
                  "transaction_id": "String",
                  "orphanage_id": "Number (if donation_for is 'orphanage')",
                  "campaign_id": "Number (if donation_for is 'campaign')",
                  "campaign_title": "String (if donation_for is 'campaign')",
                  "donation_for": "String ('orphanage' or 'campaign')"
                },
                // ... more donation objects
              ]
            }
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `404 Not Found`:
            ```json
            {
              "message": "User not found"
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "Server error while fetching user."
            }
            ```
  * **PUT /api/users/profile** - Update the authenticated user's profile (Requires Bearer Token)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Request Body:** (At least one field is optional)
        ```json
        {
          "first_name": "String (Optional, cannot be empty)",
          "last_name": "String (Optional, cannot be empty)",
          "phone_number": "String (Optional, maximum 15 characters)"
        }
        ```
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "message": "Profile updated successfully"
            }
            ```
          * `400 Bad Request`:
            ```json
            {
              "errors": [
                {
                  "msg": "First name cannot be empty",
                  "param": "first_name",
                  "location": "body"
                },
                // ... other validation errors
              ]
            }
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `500 Internal Server Error`:
            ```json
            {
              "message": "Error updating profile"
            }
            ```
  * **POST /api/users/addDonation** - Add a new donation for the authenticated donor (Requires Bearer Token and 'donor' role)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Request Body:** (Details of the donation would be defined in `donationController.addDonation`)
        ```json
        {
          // ... Donation details (e.g., amount, currency, payment_method, donation_for, orphanage_id/campaign_id)
        }
        ```
      * **Responses:** (Defined in `donationController.addDonation`)
          * `201 Created`: (Successful donation)
          * `400 Bad Request`: (Invalid donation data)
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `403 Forbidden`: (If the authenticated user does not have the 'donor' role)
          * `500 Internal Server Error`: (Error during donation processing)
  * **POST /api/users/addReview** - Add a review for an orphanage by the authenticated donor (Requires Bearer Token and 'donor' role)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Request Body:**
        ```json
        {
          "orphanage_id": "Number (Required)",
          "rating": "Number (Required)",
          "comment": "String (Required)"
        }
        ```
      * **Responses:**
          * `201 Created`:
            ```json
            {
              "message": "Review added successfully."
            }
            ```
          * `400 Bad Request`:
            ```json
            {
              "message": "orphanage_id, rating, and comment are required."
            }
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `403 Forbidden`: (If the authenticated user does not have the 'donor' role)
          * `404 Not Found`:
            ```json
            {
              "message": "Orphanage not found"
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "Database error"
            }
            ```
            or
            ```json
            {
              "message": "Error adding review."
            }
            


### /api/donations Endpoint

This endpoint provides functionalities for recording donations, retrieving donation history for users, viewing all donations (admin), tracking specific donations, creating emergency campaigns, and retrieving user-specific campaigns.

  * **POST /api/donations/addDonation** - Record a new donation (Requires Bearer Token and 'donor' role)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Request Body:**
        ```json
        {
          "user_id": "Number (Required, ID of the donating user)",
          "type": "String (Required, e.g., 'one-time', 'recurring')",
          "amount": "Number (Required, donation amount)",
          "orphanage_id": "Number (Conditional, required if 'donation_for' is 'orphanage')",
          "campaign_id": "Number (Conditional, required if 'donation_for' is 'emergency_campaign')",
          "category": "String (Optional, e.g., 'food', 'medical')",
          "donation_for": "String (Required, either 'orphanage' or 'emergency_campaign')"
        }
        ```
      * **Responses:**
          * `201 Created`:
            ```json
            {
              "message": "Donation recorded",
              "donationId": "Number",
              "donations": [
                {
                  "id": "Number",
                  "user_id": "Number",
                  "type": "String",
                  "amount": "Number",
                  "orphanage_id": "Number (or null)",
                  "campaign_id": "Number (or null)",
                  "category": "String (or null)",
                  "donation_for": "String",
                  "remaining_balance": "Number",
                  "created_at": "String (ISO 8601 format)",
                  "updated_at": "String (ISO 8601 format)",
                  "campaign_title": "String (if donation was for a campaign)"
                }
              ]
            }
            ```
          * `400 Bad Request`:
            ```json
            {
              "message": "orphanage_id is required for orphanage donations"
            }
            ```
            or
            ```json
            {
              "message": "campaign_id is required for campaign donations"
            }
            ```
            or
            ```json
            {
              "message": "Donation exceeds campaign goal. Only $<remaining_amount> remaining."
            }
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `403 Forbidden`:
            ```json
            {
              "message": "Access denied. Donors only."
            }
            ```
          * `404 Not Found`:
            ```json
            {
              "message": "User not found."
            }
            ```
            or
            ```json
            {
              "message": "Campaign not found"
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "<Error message from database>"
            }
            ```
            or
            ```json
            {
              "message": "Donation recorded, but failed to update campaign amount."
            }
            ```
  * **GET /api/donations/** - Get all donations (Requires Bearer Token, likely for 'admin' role - authorization middleware not fully shown here)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Responses:**
          * `200 OK`:
            ```json
            [
              {
                "id": "Number",
                "user_id": "Number",
                "type": "String",
                "amount": "Number",
                "orphanage_id": "Number (or null)",
                "campaign_id": "Number (or null)",
                "category": "String (or null)",
                "donation_for": "String",
                "remaining_balance": "Number",
                "created_at": "String (ISO 8601 format)",
                "updated_at": "String (ISO 8601 format)",
                "first_name": "String (Donor's first name)",
                "last_name": "String (Donor's last name)"
              },
              // ... more donation objects
            ]
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `500 Internal Server Error`:
            ```json
            {
              "message": "<Error message from database>"
            }
            ```
  * **GET /api/donations/user/:userId** - Get donations for a specific user (Requires Bearer Token)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Path Parameter:** `userId` (Number) - The ID of the user whose donations are being requested.
      * **Responses:**
          * `200 OK`:
            ```json
            [
              {
                "id": "Number",
                "user_id": "Number",
                "type": "String",
                "amount": "Number",
                "orphanage_id": "Number (or null)",
                "campaign_id": "Number (or null)",
                "category": "String (or null)",
                "donation_for": "String",
                "remaining_balance": "Number",
                "created_at": "String (ISO 8601 format)",
                "updated_at": "String (ISO 8601 format)",
                "campaign_title": "String (if donation was for a campaign)"
              },
              // ... more donation objects
            ]
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `500 Internal Server Error`:
            ```json
            {
              "message": "<Error message from database>"
            }
            ```
  * **GET /api/donations/campaigns/:user\_id** - Get all emergency campaigns (Requires Bearer Token and 'donor' role)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Path Parameter:** `user_id` (Number) - The ID of the user making the request (though the response shows all campaigns).
      * **Responses:**
          * `200 OK`:
            ```json
            [
              {
                "id": "Number",
                "title": "String",
                "amount": "Number (Goal amount)",
                "orphanage_name": "String"
              },
              // ... more campaign objects
            ]
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `403 Forbidden`:
            ```json
            {
              "message": "Access denied. Donors only."
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "<Error message from database>"
            }
            ```
  * **POST /api/donations/create/:orphanage\_id** - Create a new emergency campaign (Authorization and specific user roles likely required but not fully shown)
      * **Path Parameter:** `orphanage_id` (Number) - The ID of the orphanage the campaign is for.
      * **Request Body:**
        ```json
        {
          "title": "String (Required)",
          "amount": "Number (Required, goal amount for the campaign)",
          "ended_at": "String (Required, date/time when the campaign ends)"
        }
        ```
      * **Responses:**
          * `201 Created`:
            ```json
            {
              "message": "Campaign created and donors notified"
            }
            ```
          * `400 Bad Request`: (Validation errors)
          * `500 Internal Server Error`:
            ```json
            {
              "message": "<Error message from database>"
            }
            ```
  * **GET /api/donations/track/:donationId** - Get tracking details for a specific donation (Requires Bearer Token)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Path Parameter:** `donationId` (Number) - The ID of the donation to track.
      * **Responses:**
          * `200 OK`:
            ```json
            [
              {
                "tracking_id": "Number",
                "donation_id": "Number",
                "status": "String",
                "updated_at": "String (ISO 8601 format)"
              },
              // ... tracking events
            ]
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `500 Internal Server Error`:
            ```json
            {
              "message": "<Error message from database>"
            }
            ```
  * **GET /api/donations/campaign/:campaign\_id** - Get details for a specific campaign (Authorization might be required)
      * **Path Parameter:** `campaign_id` (Number) - The ID of the campaign to retrieve.
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "message": "Campaign details retrieved successfully",
              "campaign": {
                "id": "Number",
                "goal_amount": "Number",
                "amount_raised": "Number"
              }
            }
            ```
          * `404 Not Found`:
            ```json
            {
              "message": "Campaign not found"
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "Database error",
              "error": "<Error message>"
            }
            ```





### /api/orphanages Endpoint

This endpoint provides functionalities for adding orphanages, retrieving orphanage details, posting service requests, retrieving requests for an orphanage, recording donation usage by an orphanage, retrieving donations made to an orphanage, viewing donation usage history, and viewing the balance of a donation.

  * **POST /api/orphanages/add** - Add a new orphanage (Requires Bearer Token and 'admin' role)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Request Body:**
        ```json
        {
          "name": "String (Required)",
          "city": "String (Required)",
          "address": "String (Required)",
          "contact_email": "String (Required, valid email format)"
        }
        ```
      * **Responses:**
          * `201 Created`:
            ```json
            {
              "message": "Orphanage added successfully",
              "orphanageId": "Number"
            }
            ```
          * `400 Bad Request`:
            ```json
            {
              "errors": [
                {
                  "msg": "Orphanage name is required",
                  "param": "name",
                  "location": "body"
                },
                // ... other validation errors
              ]
            }
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `403 Forbidden`:
            ```json
            {
              "message": "Access denied. Admins only."
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "Database error"
            }
            ```
  * **GET /api/orphanages/:id** - Get details of a specific orphanage by ID
      * **Path Parameter:** `id` (Number) - The ID of the orphanage to retrieve.
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "id": "Number",
              "name": "String",
              "city": "String",
              "address": "String",
              "contact_email": "String",
              "created_at": "String (ISO 8601 format)",
              "updated_at": "String (ISO 8601 format)"
            }
            ```
          * `400 Bad Request`:
            ```json
            {
              "message": "Invalid orphanage ID"
            }
            ```
          * `404 Not Found`:
            ```json
            {
              "message": "Orphanage not found"
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "Database error"
            }
            ```
  * **POST /api/orphanages/:orphanage\_id/requests** - Post a new service request for an orphanage (Requires Bearer Token)
      * **Path Parameter:** `orphanage_id` (Number) - The ID of the orphanage making the request.
      * **Request Body:**
        ```json
        {
          "service_needed": "String (Required)",
          "description": "String (Required)",
          "needed_date": "String (Required, date in YYYY-MM-DD format)"
        }
        ```
      * **Responses:**
          * `201 Created`:
            ```json
            {
              "message": "Request posted and volunteers matched successfully.",
              "requestId": "Number",
              "matchedVolunteers": [
                "Number (User ID of matched volunteer)"
                // ... more volunteer IDs
              ]
            }
            ```
          * `400 Bad Request`: (Validation errors)
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `500 Internal Server Error`:
            ```json
            {
              "error": "Failed to create request"
            }
            ```
            or
            ```json
            {
              "error": "Failed to match volunteers"
            }
            ```
  * **GET /api/orphanages/requests/:orphanageId** - Get all service requests for a specific orphanage (Requires Bearer Token)
      * **Path Parameter:** `orphanageId` (Number) - The ID of the orphanage to retrieve requests for.
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "requests": [
                {
                  "request_id": "Number",
                  "orphanage_id": "Number",
                  "service_needed": "String",
                  "description": "String",
                  "needed_date": "String (YYYY-MM-DD)",
                  "created_at": "String (ISO 8601 format)",
                  "updated_at": "String (ISO 8601 format)"
                },
                // ... more request objects
              ]
            }
            ```
          * `400 Bad Request`:
            ```json
            {
              "message": "Invalid orphanage ID"
            }
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `500 Internal Server Error`:
            ```json
            {
              "message": "Internal server error"
            }
            ```
  * **POST /api/orphanages/usage** - Record donation usage by an orphanage (Requires Bearer Token)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Request Body:**
        ```json
        {
          "donation_id": "Number (Required)",
          "usage_description": "String (Required)",
          "amount_used": "Number (Required)",
          "used_date": "String (Required, date in YYYY-MM-DD format)"
        }
        ```
      * **Responses:**
          * `201 Created`:
            ```json
            {
              "message": "Donation usage recorded successfully",
              "newRemainingBalance": "Number"
            }
            ```
          * `400 Bad Request`:
            ```json
            {
              "message": "All fields are required"
            }
            ```
            or
            ```json
            {
              "message": "<Error message about insufficient balance or donation not found>"
            }
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `500 Internal Server Error`: (Database error)
  * **GET /api/orphanages/donations/:id** - Get all donations made to a specific orphanage
      * **Path Parameter:** `id` (Number) - The ID of the orphanage to retrieve donations for.
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "donations": [
                {
                  "id": "Number",
                  "user_id": "Number",
                  "type": "String",
                  "amount": "Number",
                  "orphanage_id": "Number",
                  "campaign_id": "Number (or null)",
                  "category": "String (or null)",
                  "donation_for": "String",
                  "remaining_balance": "Number",
                  "created_at": "String (ISO 8601 format)",
                  "updated_at": "String (ISO 8601 format)"
                },
                // ... more donation objects
              ]
            }
            ```
          * `400 Bad Request`:
            ```json
            {
              "message": "Invalid orphanage ID"
            }
            ```
          * `404 Not Found`:
            ```json
            {
              "message": "No donations found for this orphanage"
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "Internal server error"
            }
            ```
  * **GET /api/orphanages/:orphanageId/orphans** - Get all orphans associated with a specific orphanage
      * **Path Parameter:** `orphanageId` (Number) - The ID of the orphanage to retrieve orphans for.
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "orphans": [
                {
                  "orphan_id": "Number",
                  "orphanage_id": "Number",
                  "first_name": "String",
                  "last_name": "String",
                  "date_of_birth": "String (YYYY-MM-DD)",
                  "gender": "String",
                  "medical_conditions": "String (or null)",
                  "special_needs": "String (or null)",
                  "created_at": "String (ISO 8601 format)",
                  "updated_at": "String (ISO 8601 format)"
                },
                // ... more orphan objects
              ]
            }
            ```
          * `400 Bad Request`:
            ```json
            {
              "message": "Invalid orphanage ID"
            }
            ```
          * `404 Not Found`:
            ```json
            {
              "message": "No orphans found for this orphanage"
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "Internal server error"
            }
            ```
  * **GET /api/orphanages/usage/:donationId** - Get usage history for a specific donation (Requires Bearer Token)
      * **Path Parameter:** `donationId` (Number) - The ID of the donation to retrieve usage history for.
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "usage": [
                {
                  "id": "Number",
                  "donation_id": "Number",
                  "usage_description": "String",
                  "amount_used": "Number",
                  "used_date": "String (YYYY-MM-DD)",
                  "created_at": "String (ISO 8601 format)",
                  "updated_at": "String (ISO 8601 format)"
                },
                // ... more usage objects
              ]
            }
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `500 Internal Server Error`:
            ```json
            {
              "message": "Error fetching usage"
            }
            ```
          * `404 Not Found`:
            ```json
            {
              "message": "No usage found for this donation"
            }
            ```
  * **GET /api/orphanages/balance/:donationId** - Get the balance summary for a specific donation (Requires Bearer Token)
      * **Path Parameter:** `donationId` (Number) - The ID of the donation to retrieve the balance for.
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "total_donated": "Number",
              "total_used": "Number",
              "remaining": "Number"
            }
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `404 Not Found`:
            ```json
            {
              "message": "Donation not found"
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "Error fetching balance"
            }
            ```
  * **GET /api/orphanages/usage/:donationId** - Get donation usage details along with associated orphans (Requires Bearer Token)
      * **Path Parameter:** `donationId` (Number) - The ID of the donation.
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "usages": [
                {
                  "id": "Number",
                  "donation_id": "Number",
                  "usage_description": "String",
                  "amount_used": "Number",
                  "used_date": "String (YYYY-MM-DD)",
                  "created_at": "String",
                  "updated_at": "String",
                  "orphans": [
                    {
                      "orphan_id": "Number",
                      "orphanage_id": "Number",
                      "first_name": "String",
                      "last_name": "String",
                      // ... other orphan details
                    },
                    // ... more orphan objects for this usage
                  ]
                },
                // ... more usage objects
              ]
            }
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `404 Not Found`:
            ```json
            {
              "message": "No usage found for this donation"
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "Error fetching usage"
            }
            ```
            or
            ```json
            {
              "message": "Error fetching orphans"
            }
            ```


### /api/orphans Endpoint

This endpoint provides functionalities for adding new orphans, updating orphan profiles, retrieving all orphans (with sponsor information), sponsoring an orphan, retrieving sponsored and unsponsored orphans by orphanage, and managing the beneficiaries of donation usage.

  * **POST /api/orphans/add** - Add a new orphan (Requires Bearer Token and 'admin' role)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Request Body:**
        ```json
        {
          "name": "String (Required)",
          "age": "Number (Required)",
          "education_status": "String (Optional)",
          "health_condition": "String (Optional)",
          "photo_url": "String (Optional)",
          "orphanage_id": "Number (Required)"
        }
        ```
      * **Responses:**
          * `201 Created`:
            ```json
            {
              "message": "Orphan added",
              "orphanId": "Number"
            }
            ```
          * `400 Bad Request`: (Validation errors, if any were defined in the controller)
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `403 Forbidden`:
            ```json
            {
              "message": "Access denied. Admins only."
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "<Error message from database>"
            }
            ```
  * **PUT /api/orphans/update/:orphanId** - Update an existing orphan's profile (Requires Bearer Token and 'admin' role)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Path Parameter:** `orphanId` (Number) - The ID of the orphan to update.
      * **Request Body:** (At least one of these fields is typically expected)
        ```json
        {
          "health_condition": "String (Optional)",
          "education_status": "String (Optional)",
          "photo_url": "String (Optional)"
        }
        ```
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "message": "Orphan profile updated successfully"
            }
            ```
          * `400 Bad Request`: (Validation errors, if any)
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `403 Forbidden`:
            ```json
            {
              "message": "Access denied. Admins only."
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "<Error message from database>"
            }
            ```
  * **GET /api/orphans/** - Get all orphans with their sponsor information
      * **Responses:**
          * `200 OK`:
            ```json
            [
              {
                "orphan_id": "Number",
                "name": "String",
                "age": "Number",
                "education_status": "String (or null)",
                "health_condition": "String (or null)",
                "photo_url": "String (or null)",
                "orphanage_id": "Number",
                "created_at": "String (ISO 8601 format)",
                "updated_at": "String (ISO 8601 format)",
                "first_name": "String (Sponsor's first name, or null if not sponsored)",
                "last_name": "String (Sponsor's last name, or null if not sponsored)",
                "email": "String (Sponsor's email, or null if not sponsored)"
              },
              // ... more orphan objects
            ]
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "<Error message from database>"
            }
            ```
  * **POST /api/orphans/sponsor/:orphanId** - Sponsor an orphan (Requires Bearer Token and 'sponsor' role)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Path Parameter:** `orphanId` (Number) - The ID of the orphan to sponsor.
      * **Request Body:**
        ```json
        {
          "user_id": "Number (Required, your user ID as the sponsor)",
          "amount": "Number (Required, sponsorship amount)",
          "start_date": "String (Required, YYYY-MM-DD)",
          "end_date": "String (Optional, YYYY-MM-DD)"
        }
        ```
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "message": "Orphan sponsored successfully",
              "sponsorshipId": "Number"
            }
            ```
          * `400 Bad Request`: (Validation errors, if any)
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `403 Forbidden`:
            ```json
            {
              "message": "Only sponsors can sponsor orphans"
            }
            ```
          * `404 Not Found`:
            ```json
            {
              "message": "User not found"
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "message": "<Error message from database>",
              "details": "<Detailed error message>"
            }
            ```
  * **GET /api/orphans/sponsoredOrphans/:orphanage\_id** - Get all sponsored orphans within a specific orphanage
      * **Path Parameter:** `orphanage_id` (Number) - The ID of the orphanage.
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "sponsoredOrphans": [
                {
                  "orphan_id": "Number",
                  "orphan_name": "String",
                  "age": "Number",
                  "education_status": "String (or null)",
                  "health_condition": "String (or null)",
                  "photo_url": "String (or null)",
                  "sponsorship_id": "Number",
                  "amount": "Number",
                  "start_date": "String (YYYY-MM-DD)",
                  "end_date": "String (YYYY-MM-DD or null)",
                  "sponsor_email": "String"
                },
                // ... more sponsored orphan objects
              ]
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "error": "Internal server error"
            }
            ```
  * **GET /api/orphans/unsponsoredOrphans/:orphanage\_id** - Get all unsponsored orphans within a specific orphanage
      * **Path Parameter:** `orphanage_id` (Number) - The ID of the orphanage.
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "unsponsoredOrphans": [
                {
                  "orphan_id": "Number",
                  "orphan_name": "String",
                  "age": "Number",
                  "education_status": "String (or null)",
                  "health_condition": "String (or null)",
                  "photo_url": "String (or null)"
                },
                // ... more unsponsored orphan objects
              ]
            }
            ```
          * `500 Internal Server Error`:
            ```json
            {
              "error": "Internal server error"
            }
            ```
  * **POST /api/orphans/donation/:usageId/beneficiaries** - Add an orphan as a beneficiary to a specific donation usage (Requires Bearer Token)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Path Parameter:** `usageId` (Number) - The ID of the donation usage record.
      * **Request Body:**
        ```json
        {
          "orphanId": "Number (Required)",
          "notes": "String (Optional)"
        }
        ```
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "message": "Orphan added to donation usage"
            }
            ```
          * `400 Bad Request`:
            ```json
            {
              "message": "<Error message if orphan and donation orphanage don't match>"
            }
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `500 Internal Server Error`:
            ```json
            {
              "message": "<Error message from database>"
            }
            ```
  * **GET /api/orphans/donation/:usageId/beneficiaries** - Get all orphans who benefited from a specific donation usage (Requires Bearer Token)
      * **Request Headers:**
        ```
        Authorization: Bearer <your_auth_token>
        ```
      * **Path Parameter:** `usageId` (Number) - The ID of the donation usage record.
      * **Responses:**
          * `200 OK`:
            ```json
            [
              {
                "orphan_id": "Number",
                "name": "String",
                "age": "Number",
                "notes": "String (or null)"
              },
              // ... more orphan objects
            ]
            ```
          * `401 Unauthorized`: (If Bearer Token is missing or invalid)
          * `500 Internal Server Error`:
            ```json
            {
              "message": "<Error message from database>"
            }
            ```




You've asked to document the API endpoints for volunteers. Here they are, following the established format:

### /api/volunteers Endpoint

This endpoint provides functionalities for volunteers to register their services, view matching service requests, accept matched requests, and for manually creating volunteer-request matches.

  * **POST /api/volunteers/services** - Volunteer registers a service they can offer
      * **Request Body:**
        ```json
        {
          "user_id": "Number (Required, the ID of the volunteer user)",
          "service_type": "String (Required, e.g., 'tutoring', 'medical help', 'mentoring')",
          "description": "String (Optional, a brief description of the service)",
          "available_dates": "String (Optional, details about availability, e.g., 'Weekends', 'Evenings')"
        }
        ```
      * **Responses:**
          * `201 Created`:
            ```json
            {
              "message": "Service registered successfully."
            }
            ```
          * `400 Bad Request`: (If required fields are missing or invalid - though no explicit validation is shown in the controller)
          * `500 Internal Server Error`:
            ```json
            {
              "error": "Internal server error"
            }
            ```
  * **GET /api/volunteers/:id/matches** - Volunteer views service requests that match their registered services
      * **Path Parameter:** `id` (Number) - The ID of the volunteer user.
      * **Responses:**
          * `200 OK`:
            ```json
            [
              {
                "id": "Number (Request ID)",
                "orphanage_id": "Number",
                "service_needed": "String",
                "description": "String",
                "needed_date": "String (YYYY-MM-DD)",
                "created_at": "String (ISO 8601 format)",
                "updated_at": "String (ISO 8601 format)",
                "status": "String (e.g., 'pending')",
                "match_id": "Number (ID of the match record)"
              },
              // ... more matched request objects
            ]
            ```
          * `404 Not Found`: (If no matches are found for the volunteer ID)
          * `500 Internal Server Error`:
            ```json
            {
              "error": "Internal server error"
            }
            ```
  * **POST /api/volunteers/match/:matchId/accept** - Volunteer accepts a specific matched service request
      * **Path Parameter:** `matchId` (Number) - The ID of the `volunteer_matches` record to accept.
      * **Responses:**
          * `200 OK`:
            ```json
            {
              "message": "Match accepted."
            }
            ```
          * `404 Not Found`: (If the `matchId` does not exist)
          * `500 Internal Server Error`:
            ```json
            {
              "error": "Internal server error"
            }
            ```
  * **POST /api/volunteers/matches** - Manually create a match between a volunteer and a service request
      * **Request Body:**
        ```json
        {
          "volunteer_id": "Number (Required, the ID of the volunteer user)",
          "request_id": "Number (Required, the ID of the volunteer request)"
        }
        ```
      * **Responses:**
          * `201 Created`:
            ```json
            {
              "message": "Match created successfully."
            }
            ```
          * `400 Bad Request`: (If required fields are missing or invalid)
          * `500 Internal Server Error`:
            ```json
            {
              "error": "Internal server error"
            }
            ```

