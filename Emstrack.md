# Emstrack

## Django Configuration Files

### {emstrack}/__init__.py
* Default initilization file for Django

### {emstrack}/apps.py
* Sets up application name, for INSTALLED_APPS in settings.py

### {emstrack}/admin.py
* Register this application's models with the admin interface

## URL Mapping

### {emstrack}/urls.py
* Lists URL patterns, mapping them to functions in views.py

* **{give a brief overview of each URL pattern and which view they're mapped to}**

#### API Endpoints

1. **API Router URLs:**
   - `/api/`: Base URL for the API endpoints.
   - Includes routers for user profiles, ambulances, ambulance equipment, locations, hospital equipment, equipment items, calls, call notes, call waypoints, call priorities, call radios, and clients.

2. **API Swagger Documentation:**
   - `/swagger/`: Swagger UI for API documentation.
   - `/swagger.json`: JSON format of the API schema.

3. **User-related API Endpoints:**
   - `/api/user/<username>/password/`: Endpoint to manage MQTT passwords for a specific user.
   - `/api/settings/`: Endpoint to manage MQTT settings.
   - `/api/version/`: Endpoint to retrieve the API version.

#### Internationalization and Localization Patterns

1. **Internationalized API URLs:**
   - URLs under `/api/` are internationalized using `i18n_patterns`. This allows for language-specific URLs.

#### Application-specific URLs

1. **Ambulance URLs:**
   - `/ambulance/`: Includes URLs from the 'ambulance' app.

2. **Hospital URLs:**
   - `/hospital/`: Includes URLs from the 'hospital' app.

3. **Login URLs:**
   - `/auth/`: Includes URLs from the 'login' app.

4. **Equipment URLs:**
   - `/equipment/`: Includes URLs from the 'equipment' app.

5. **Report URLs:**
   - `/report/`: Includes URLs from the 'report' app.

6. **Admin URLs:**
   - `/admin/`: Django admin interface URL.

7. **Password Change URLs:**
   - `/password_change/`: Password change view.
   - `/password_change/done/`: Password change done view.

8. **Password Reset URLs:**
   - `/password_reset/`: Password reset view.
   - `/password_reset/done/`: Password reset done view.
   - `/reset/<uidb64>/<token>/`: Password reset confirm view.
   - `/reset/done/`: Password reset complete view.

9. **Index URL:**
   - `/`: Index view.

#### Additional Information

- The project uses `drf-yasg` for generating Swagger documentation for the API.
- Authentication is required for accessing Swagger UI and some API endpoints, as specified by `login_required`.

### {emstrack}/views.py
* Functions that are called after navigating to URLs in urls.py

* **{give a brief overview of each function and what they do}**

## Database Configuration

### {emstrack}/models.py
* Defines database models, containing respective fields

* **{Describe each model, including fields, field datatype, and any helper functions}**

## Other Application Files