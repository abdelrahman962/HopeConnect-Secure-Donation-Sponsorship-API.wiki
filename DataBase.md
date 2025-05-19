## `orphans` Table

| Column Name   | Data Type     | Nullable | Key | Default | Extra          | Description                                                                  |
| ------------- | ------------- | -------- | --- | ------- | -------------- | ---------------------------------------------------------------------------- |
| `orphan_id`   | INT           | NO       | PRI | NULL    | AUTO_INCREMENT | Unique identifier for each orphan                                            |
| `name`        | VARCHAR(100)  | YES      |     | NULL    |                | Name of the orphan                                                           |
| `age`         | INT           | YES      |     | NULL    |                | Age of the orphan (in years)                                                 |
| `education_status` | TEXT          | YES      |     | NULL    |                | Current education status of the orphan                                     |
| `health_condition` | TEXT          | YES      |     | NULL    |                | Current health condition of the orphan                                     |
| `photo_url`   | TEXT          | YES      |     | NULL    |                | URL or path to the orphan's photo                                            |
| `orphanage_id`  | INT           | YES      | MUL | NULL    |                | Foreign key referencing the `orphanages` table                               |

## `users` Table

| Column Name           | Data Type                                   | Nullable | Key | Default           | Extra             | Description                                                                     |
| --------------------- | ------------------------------------------- | -------- | --- | ----------------- | ----------------- | ------------------------------------------------------------------------------- |
| `user_id`             | INT                                         | NO       | PRI | NULL              | AUTO_INCREMENT    | Unique identifier for each user                                               |
| `first_name`          | VARCHAR(100)                              | YES      |     | NULL              |                   | User's first name                                                               |
| `last_name`           | VARCHAR(100)                              | YES      |     | NULL              |                   | User's last name                                                                |
| `email`               | VARCHAR(255)                              | NO       | UNI | NULL              |                   | User's email address (unique)                                                   |
| `password`            | VARCHAR(255)                              | NO       |     | NULL              |                   | Hashed password of the user                                                     |
| `phone_number`        | VARCHAR(20)                               | YES      |     | NULL              |                   | User's phone number                                                               |
| `role`                | ENUM('donor','sponsor','volunteer','admin') | NO       |     | NULL              |                   | User's role in the system                                                       |
| `verification_status` | TINYINT(1)                                | YES      |     | 0                 |                   | Indicates if the user's email is verified (0=no, 1=yes)                         |
| `verification_code`   | VARCHAR(10)                               | YES      |     | NULL              |                   | Code used for email verification                                                  |
| `created_at`          | TIMESTAMP                                   | YES      |     | CURRENT_TIMESTAMP | DEFAULT_GENERATED | Timestamp of when the user account was created                                    |

## `donations` Table

| Column Name        | Data Type                                         | Nullable | Key | Default           | Extra             | Description                                                                                             |
| ------------------ | ------------------------------------------------- | -------- | --- | ----------------- | ----------------- | ------------------------------------------------------------------------------------------------------- |
| `id`               | INT                                               | NO       | PRI | NULL              | AUTO_INCREMENT    | Unique identifier for each donation                                                                     |
| `user_id`          | INT                                               | YES      | MUL | NULL              |                   | Foreign key referencing the `users` table (donor)                                                       |
| `type`             | ENUM('money','clothes','food','education')      | YES      |     | NULL              |                   | Type of donation made                                                                                   |
| `amount`           | DECIMAL(10,2)                                     | YES      |     | NULL              |                   | Amount donated (if `type` is 'money')                                                                   |
| `orphanage_id`     | INT                                               | YES      | MUL | NULL              |                   | Foreign key referencing the `orphanages` table (recipient)                                                |
| `created_at`       | TIMESTAMP                                         | YES      |     | CURRENT_TIMESTAMP | DEFAULT_GENERATED | Timestamp of when the donation was recorded                                                             |
| `category`         | ENUM('general','education','medical')           | YES      |     | 'general'         |                   | Category of the donation                                                                                |
| `campaign_id`      | INT                                               | YES      | MUL | NULL              |                   | Foreign key referencing a `campaigns` table (if applicable)                                             |
| `donation_for`     | ENUM('orphanage','campaign')                      | YES      |     | 'orphanage'       |                   | Specifies if the donation was for an orphanage or a campaign                                          |
| `remaining_balance`| DECIMAL(10,2)                                     | YES      |     | NULL              |                   | Remaining balance of the donation (for tracking usage)                                                |

## `orphanages` Table

| Column Name    | Data Type     | Nullable | Key | Default           | Extra             | Description                                                                     |
| -------------- | ------------- | -------- | --- | ----------------- | ----------------- | ------------------------------------------------------------------------------- |
| `id`           | INT           | NO       | PRI | NULL              | AUTO_INCREMENT    | Unique identifier for each orphanage                                          |
| `name`         | VARCHAR(255)  | YES      |     | NULL              |                   | Name of the orphanage                                                             |
| `city`         | VARCHAR(100)  | YES      |     | NULL              |                   | City where the orphanage is located                                               |
| `address`      | TEXT          | YES      |     | NULL              |                   | Full address of the orphanage                                                     |
| `contact_email`| VARCHAR(255)  | YES      |     | NULL              |                   | Contact email address of the orphanage                                            |
| `verified`     | TINYINT(1)    | YES      |     | 0                 |                   | Indicates if the orphanage is verified (0=no, 1=yes)                             |
| `created_at`   | TIMESTAMP     | YES      |     | CURRENT_TIMESTAMP | DEFAULT_GENERATED | Timestamp of when the orphanage was registered                                    |

## `reviews` Table

| Column Name   | Data Type | Nullable | Key | Default           | Extra          | Description                                                                  |
| ------------- | --------- | -------- | --- | ----------------- | -------------- | ---------------------------------------------------------------------------- |
| `id`          | INT       | NO       | PRI | NULL              | AUTO_INCREMENT | Unique identifier for each review                                            |
| `user_id`     | INT       | YES      | MUL | NULL              |                | Foreign key referencing the `users` table (reviewer)                           |
| `orphanage_id`| INT       | YES      | MUL | NULL              |                | Foreign key referencing the `orphanages` table                               |
| `rating`      | INT       | YES      |     | NULL              |                | Rating given by the user (e.g., 1-5 stars)                                     |
| `comment`     | TEXT      | YES      |     | NULL              |                | Optional comment accompanying the rating                                       |
| `created_at`  | TIMESTAMP | YES      |     | CURRENT_TIMESTAMP | DEFAULT_GENERATED | Timestamp of when the review was submitted                                     |

## `donation_usage` Table

| Column Name       | Data Type     | Nullable | Key | Default | Extra          | Description                                                                     |
| ----------------- | ------------- | -------- | --- | ------- | -------------- | ------------------------------------------------------------------------------- |
| `id`              | INT           | NO       | PRI | NULL    | AUTO_INCREMENT | Unique identifier for each donation usage record                                 |
| `donation_id`     | INT           | NO       | MUL | NULL    |                | Foreign key referencing the `donations` table                                     |
| `usage_description` | TEXT          | NO       |     | NULL    |                | Description of how the donation was used                                        |
| `amount_used`     | DECIMAL(10,2) | NO       |     | NULL    |                | Amount of the donation used for this purpose                                     |
| `used_date`       | DATE          | NO       |     | NULL    |                | Date when the donation amount was used                                          |

## `donation_tracking` Table

| Column Name       | Data Type                                   | Nullable | Key | Default           | Extra             | Description                                                                                                 |
| ----------------- | ------------------------------------------- | -------- | --- | ----------------- | ----------------- | ----------------------------------------------------------------------------------------------------------- |
| `id`              | INT                                         | NO       | PRI | NULL              | AUTO_INCREMENT    | Unique identifier for each tracking record                                                                |
| `donation_id`     | INT                                         | YES      | MUL | NULL              |                   | Foreign key referencing the `donations` table                                                               |
| `photo_url`       | TEXT                                        | YES      |     | NULL              |                   | URL or path to a photo related to the donation usage                                                        |
| `update_time`     | TIMESTAMP                                   | YES      |     | CURRENT_TIMESTAMP | DEFAULT_GENERATED | Timestamp of when this tracking information was updated                                                     |
| `recipient_id`    | INT                                         | NO       |     | NULL              |                   | ID of the recipient (orphanage or emergency campaign)                                                       |
| `recipient_type`  | ENUM('orphanage','emergency_campaign')    | NO       |     | NULL              |                   | Type of recipient                                                                                           |
| `recipient_name`  | VARCHAR(255)                              | YES      |     | NULL              |                   | Name of the recipient                                                                                       |
| `recipient_details` | TEXT                                        | YES      |     | NULL              |                   | Additional details about the recipient or the usage context                                                   |

## `donation_usage_orphans` Table

| Column Name | Data Type | Nullable | Key | Default | Extra          | Description                                                                             |
| ----------- | --------- | -------- | --- | ------- | -------------- | --------------------------------------------------------------------------------------- |
| `id`        | INT       | NO       | PRI | NULL    | AUTO_INCREMENT | Unique identifier for the association                                                   |
| `usage_id`  | INT       | NO       | MUL | NULL    |                | Foreign key referencing the `donation_usage` table                                        |
| `orphan_id` | INT       | NO       | MUL | NULL    |                | Foreign key referencing the `orphans` table                                               |
| `notes`     | TEXT      | YES      |     | NULL    |                | Optional notes regarding the orphan's benefit from the usage                               |

## `emergency_campaigns` Table

| Column Name    | Data Type     | Nullable | Key | Default | Extra          | Description                                                                        |
| -------------- | ------------- | -------- | --- | ------- | -------------- | ---------------------------------------------------------------------------------- |
| `id`           | INT           | NO       | PRI | NULL    | AUTO_INCREMENT | Unique identifier for each emergency campaign                                     |
| `title`        | VARCHAR(100)  | NO       |     | NULL    |                | Title of the emergency campaign                                                    |
| `amount`       | DECIMAL(10,2) | NO       |     | NULL    |                | Target amount for the emergency campaign                                           |
| `ended_at`     | TIMESTAMP     | YES      |     | NULL    |                | Timestamp when the campaign ended (or null if ongoing)                               |
| `orphanage_id`   | INT           | YES      |     | NULL    |                | Foreign key referencing the `orphanages` table (organizer)                           |

## `sponsorships` Table

| Column Name     | Data Type     | Nullable | Key | Default | Extra          | Description                                                                     |
| --------------- | ------------- | -------- | --- | ------- | -------------- | ------------------------------------------------------------------------------- |
| `sponsorship_id`| INT           | NO       | PRI | NULL    | AUTO_INCREMENT | Unique identifier for each sponsorship record                                   |
| `user_id`       | INT           | YES      | MUL | NULL    |                | Foreign key referencing the `users` table (sponsor)                               |
| `orphan_id`     | INT           | YES      | MUL | NULL    |                | Foreign key referencing the `orphans` table (sponsored)                           |
| `amount`        | DECIMAL(10,2) | YES      |     | NULL    |                | Amount of the sponsorship                                                         |
| `start_date`    | DATE          | YES      |     | NULL    |                | Date when the sponsorship started                                                 |
| `end_date`      | DATE          | YES      |     | NULL    |                | Date when the sponsorship ended (or null if ongoing)                               |

## `volunteer_requests` Table

| Column Name    | Data Type     | Nullable | Key | Default | Extra          | Description                                                                        |
| -------------- | ------------- | -------- | --- | ------- | -------------- | ---------------------------------------------------------------------------------- |
| `id`           | INT           | NO       | PRI | NULL    | AUTO_INCREMENT | Unique identifier for each volunteer request                                      |
| `orphanage_id`   | INT           | YES      | MUL | NULL    |                | Foreign key referencing the `orphanages` table (requesting)                         |
| `service_needed`| VARCHAR(100)  | YES      |     | NULL    |                | Type of service needed (e.g., tutoring, medical help)                               |
| `description`   | TEXT          | YES      |     | NULL    |                | Detailed description of the volunteer need                                          |
| `needed_date`   | DATE          | YES      |     | NULL    |                | Date when the volunteer service is needed                                           |

## `volunteer_matches` Table

| Column Name  | Data Type                                   | Nullable | Key | Default   | Extra          | Description                                                                  |
| ------------ | ------------------------------------------- | -------- | --- | --------- | -------------- | ---------------------------------------------------------------------------- |
| `id`         | INT                                         | NO       | PRI | NULL      | AUTO_INCREMENT | Unique identifier for each volunteer match                                     |
| `volunteer_id` | INT                                         | YES      | MUL | NULL      |                | Foreign key referencing the `users` table (volunteer)                             |
| `request_id` | INT                                         | YES      | MUL | NULL      |                | Foreign key referencing the `volunteer_requests` table                            |
| `status`     | ENUM('pending','accepted','completed')    | YES      |     | 'pending' |                | Current status of the volunteer match                                         |

## `volunteer_services` Table

| Column Name     | Data Type     | Nullable | Key | Default | Extra          | Description                                                                       |
| --------------- | ------------- | -------- | --- | ------- | -------------- | --------------------------------------------------------------------------------- |
| `id`            | INT           | NO       | PRI | NULL    | AUTO_INCREMENT | Unique identifier for each registered volunteer service                            |
| `user_id`       | INT           | YES      | MUL | NULL    |                | Foreign key referencing the `users` table (volunteer)                               |
| `service_type`  | VARCHAR(100)  | YES      |     | NULL    |                | Type of service the volunteer offers (e.g., tutoring)                             |
| `description`   | TEXT          | YES      |     | NULL    |                | Detailed description of the service offered                                       |
| `available_dates` | TEXT          | YES      |     | NULL    |                | Information about the volunteer's availability                                      |
_______________________________________________________________________________________            
# Explanations:



### 1. Orphan Profiles & Sponsorships

* The `orphans` table stores detailed information about each child in the program.
* The `sponsorships` table directly links `users` (acting as sponsors) to specific `orphans`. This table tracks crucial details of the sponsorship, including the `amount` pledged, the `start_date`, and the `end_date` of the support.

### 2. Donation Management System

* The `donations` table serves as a central record of all financial and in-kind contributions made by `users`. It specifies the `type` of donation (e.g., money, clothes, food), the `amount` if monetary, the `orphanage_id` that received it, and the associated `campaign_id` if applicable.
* The `donation_usage` table provides a detailed breakdown of how specific donations are utilized. It links back to the `donations` table and includes a `usage_description`, the `amount_used` for a particular purpose, and the `used_date`.
* The `donation_usage_orphans` table establishes a connection between specific records in the `donation_usage` table and the individual `orphan_id`s that directly benefited from that usage. This allows for tracking the impact of donations on specific children.
* The `donation_tracking` table offers updates and proof of donation utilization. This includes a `photo_url` providing visual evidence and detailed `recipient_id`, `recipient_type` (orphanage or emergency campaign), and `recipient_name`.

### 3. Volunteer & Service Matching

* The `users` table includes a specific role for individuals who are `volunteer`s.
* The `volunteer_services` table lists the various services offered by these volunteers, along with their `available_dates`.
* The `volunteer_requests` table, associated with specific `orphanage_id`s, details the `service_needed` and the `needed_date` for volunteer assistance.
* The `volunteer_matches` table facilitates the connection between volunteers (identified by `volunteer_id` from the `users` table) and specific `volunteer_requests` (identified by `request_id`). It also tracks the `status` of these matches (e.g., pending, accepted, completed).

### 4. Trust & Transparency

* The `users` table includes a `verification_status` to indicate the level of trust associated with donors, sponsors, and volunteers.
* The `orphanages` table has a `verified` status to denote that the organization has been vetted.
* The `reviews` table allows `users` to provide a `rating` and a textual `comment` on their experiences with different `orphanages`, fostering community feedback.
* The inclusion of a `photo_url` and detailed recipient information in the `donation_tracking` table enhances transparency regarding the use of donated resources.
* The `donation_usage` and `donation_usage_orphans` tables provide a granular view of how donations are directly benefiting the orphans.

### 5. Emergency Support System

* The `emergency_campaigns` table stores critical information about specific fundraising efforts launched in response to urgent needs. This includes the campaign `title`, the target `amount`, the `ended_at` timestamp (if the campaign has concluded), and the `orphanage_id` organizing the campaign.
* The `donations` table can link individual donations to a specific `campaign_id`, allowing for the tracking of funds raised for particular emergencies.
* The `donation_tracking` table can record the utilization of funds specifically directed towards `emergency_campaign` recipients.

### 6. Logistics & Resource Distribution

* The `donations` table tracks the `type` of donation, including tangible goods such as 'clothes' and 'food'.
* The `donation_usage` table provides details on how these non-monetary donations are being utilized within the orphanages.
* The `orphanages` table contains `address` information, which is crucial for the physical distribution of resources.

### 7. Revenue Model & Sustainability

* The `donations` table records direct financial contributions from `users`, forming a primary revenue stream.
* The `sponsorships` table represents a more sustainable form of support, providing recurring contributions for the well-being of individual `orphans`.

In summary, the database is thoughtfully structured to create a comprehensive ecosystem connecting users with orphanages and the children they support through various means, including donations, sponsorships, and volunteerism. The design emphasizes meticulous tracking of resource allocation and incorporates features to promote trust and transparency across the platform.