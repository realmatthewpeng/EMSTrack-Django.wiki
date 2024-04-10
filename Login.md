# {Login}

## Django Configuration Files

### {Login}/__init__.py
* Default initilization file for Django

### {Login}/apps.py
* Sets up application name, for INSTALLED_APPS in settings.py

### {Login}/admin.py
* Register this application's models with the admin interface


## URL Mapping

### {Login}/urls.py
* Lists URL patterns, mapping them to functions in views.py

* Login/Logout URLs:
  * /login/: Login view (views.LoginView).
  * /logout/: Logout view (views.LogoutView).

* Signup URL:
  * /signup/: Signup view (views.SignupView).

* User Admin URLs:
  * /user/: List user view (views.UserAdminListView).
  * /user/create/: Create user view (views.UserAdminCreateView).
  * /user/detail/<pk>/: Detail user view (views.UserAdminDetailView).
  * /user/update/<pk>/: Update user view (views.UserAdminUpdateView).
  * /user/export/: Export user data view (views.UserExportView).
  * /user/import/: Import user data view (views.UserImportView).
  * /user/process_import/: Process imported user data view (views.UserProcessImportView).

* Group Admin URLs:
  * /group/: List group view (views.GroupAdminListView).
  * /group/create/: Create group view (views.GroupAdminCreateView).
  * /group/detail/<pk>/: Detail group view (views.GroupAdminDetailView).
  * /group/update/<pk>/: Update group view (views.GroupAdminUpdateView).
  * /group/export/: Export group data view (views.GroupExportView).
  * /group/import/: Import group data view (views.GroupImportView).
  * /group/process_import/: Process imported group data view (views.GroupProcessImportView).
  * /group/export_ambulance_permissions/: Export group ambulance permissions view (views.GroupAmbulancePermissionExportView).
  * /group/export_hospital_permissions/: Export group hospital permissions view (views.GroupHospitalPermissionExportView).
  * /group/import_ambulance_permissions/: Import group ambulance permissions view (views.GroupAmbulancePermissionImportView).
  * /group/process_import_ambulance_permissions/: Process imported group ambulance permissions view   (views.GroupAmbulancePermissionProcessImportView).
  * /group/import_hospital_permissions/: Import group hospital permissions view (views.GroupHospitalPermissionImportView).
  * /group/process_import_hospital_permissions/: Process imported group hospital permissions view (views.GroupHospitalPermissionProcessImportView).

* Client Admin URLs:
  * /client/: List client view (views.ClientListView).
  * /client/detail/<pk>/: Detail client view (views.ClientDetailView).
  * /client/logout/<pk>/: Logout client view (views.ClientLogoutView).
  
* Restart URL:
  * /restart/: Restart view (views.RestartView).
  
* REST Token URL:
  * /token/: Obtain authentication token view (obtain_auth_token from rest_framework.authtoken.views).
  
* MQTT Login URLs:
  * /mqtt/login/: MQTT login view (views.MQTTLoginView).
  * /mqtt/superuser/: MQTT superuser view (views.MQTTSuperuserView).
  * /mqtt/acl/: MQTT ACL view (views.MQTTAclView).

### {Login}/views.py
* Functions that are called after navigating to URLs in urls.py
  
* SignupView:
  * Handles user signup.
  * Renders the signup form (SignupForm) on the 'index.html' template.

* LoginView:
  * Handles user login.
  * Extends Django's built-in auth_views.LoginView.
  * Overrides the form_valid method to customize behavior after successful login: Sets the session expiry to 14 days if the user is a dispatcher or has staff/superuser privileges.

* LogoutView:
  * Handles user logout.
  * Redirects to the home page ('/') after logout.

* GroupAdminDetailView:
  * Displays details of a specific group, including associated permissions and users.
  * Overrides get_context_data to include additional context data (ambulance list, hospital list, user list).

* GroupAdminCreateView:
  * Handles the creation of a new group.
  * Overrides get_success_message and get_success_url to customize success messages and redirection after creating a group.

* GroupAdminUpdateView:
  * Handles the updating of an existing group.
  * Overrides get_success_message and get_success_url to customize success messages and redirection after updating a group.
  
* UserProfileAdminInline:
  * Inline formset for updating UserProfile associated with a user.
  
* UserAdminListView:
  * Extends PaginationViewMixin and ListView.

* UserAdminDetailView:
  * Displays details of a specific user, including associated permissions, groups, and user profile.
  * Overrides get_context_data to include additional context data (ambulance list, hospital list, group list).
  
* UserAdminCreateView:
  * Handles the creation of a new user.
  * Overrides forms_valid to update UserProfile without creating (handled by a signal).
  
* UserAdminUpdateView:
  * Handles the updating of an existing user.

* ClientListView:
  * Filters clients by status (offline clients are paginated separately).

* ClientDetailView:
  * Displays details of a specific client, including associated client logs.

* RestartView:
  * Displays a modal form for restarting the system.
  * Overrides get_success_url to redirect to the URL specified in the 'next' parameter.
  * Overrides get_context_data to customize modal form content.
  * Overrides form_valid to handle the system restart logic, including clearing the permission cache.

* MQTTLoginView:
  * Authenticates the user for MQTT without logging in.
  * Uses the MQTTAuthenticationForm.
  * Logs information about the MQTT login.
  
* MQTTSuperuserView:
  * Verifies if the user is a superuser.
  * Responds with 'OK' for superusers or staff, and HttpResponseForbidden otherwise.
  * Logs information about the verification.
  
* MQTTAclView:
  * Verifies MQTT ACL (Access Control List) permissions.
  * Responds with 'OK' for allowed operations and HttpResponseForbidden for denied operations.
  * Logs information about the MQTT ACL verification.

* PasswordView:
  * Generates a temporary password for MQTT use.
  * Passwords are valid for 120 seconds.
  * Returns a hashed version of the password.

* SettingsView:
  * Retrieves current settings and options.
  * Includes settings related to ambulances, calls, equipment, etc.

* VersionView:
  * Retrieves the current version information.
  * Includes the current and minimum required versions.

* ClientLogoutView:
  * Handles the client logout process.
  * Disassociates the client from the ambulance.
  * Redirects to the client's absolute URL.

* User Import/Export:
  * UserExportView, UserImportView, UserProcessImportView
  * Exports and imports user data.
  
* Group Import/Export:
  * GroupExportView, GroupImportView, GroupProcessImportView
  * Exports and imports group data.
  
* Group Ambulance Permission Import/Export:
  * GroupAmbulancePermissionExportView, GroupAmbulancePermissionImportView, GroupAmbulancePermissionProcessImportView
  * Exports and imports group ambulance permission data.
  
* Group Hospital Permission Import/Export:
  * GroupHospitalPermissionExportView, GroupHospitalPermissionImportView, GroupHospitalPermissionProcessImportView
  * Exports and imports group hospital permission data.

## Database Configuration

### {Login}/models.py
* Defines database models, containing respective fields

* UserProfile:
  * Fields:
  * is_dispatcher: BooleanField indicating whether the user is a dispatcher.
  * mobile_number: PhoneNumberField for the user's mobile number.
 
* GroupProfile:
  * Fields:
  * description: CharField for a description of the group.
  * priority: PositiveIntegerField indicating the priority of the group.
  * can_sms_notifications: BooleanField indicating whether the group can receive SMS notifications.
  
* Permission (Abstract Model):
  * Abstract model with boolean fields can_read and can_write.
 
* UserAmbulancePermission:
  * Represents the permissions of a user for a specific ambulance.
  
* UserHospitalPermission:
  * Represents the permissions of a user for a specific hospital.
  
* GroupAmbulancePermission:
  * Represents the permissions of a group for a specific ambulance.

* GroupHospitalPermission:
  * Represents the permissions of a group for a specific hospital.
  
* TemporaryPassword:
  * Fields:
  * password: CharField for storing a temporary password.
  * created_on: DateTimeField indicating when the password was created.
  
* ClientStatus (Enum):
  * Enum representing different states of a client: online, offline, disconnected, and reconnected.
  
* ClientActivity (Enum):
  * Enum representing various activities related to a client, such as handshake, ambulance login/logout, hospital login/logout, etc.
  
* Client:
  * Represents a client, possibly a device or user, associated with an ambulance or hospital.
  * Fields:
  * client_id: CharField for a client identifier.
  * user: ForeignKey to the User model.
  * status: CharField representing the status using the ClientStatus enum.
  * ambulance: OneToOneField to the Ambulance model (can be null).
  * hospital: OneToOneField to the Hospital model (can be null).
  * updated_on: DateTimeField indicating when the client was last updated.
  * Includes logic to handle status changes, permissions checking, and logging.

* ClientLog:
  * Represents logs of activities related to a client.
  * Fields:
  * client: ForeignKey to the Client model.
  * user: ForeignKey to the User model.
  * status: CharField representing the status using the ClientStatus enum.
  * activity: CharField representing the activity using the ClientActivity enum.
  * details: CharField for additional details.
  * updated_on: DateTimeField indicating when the log entry was last updated.

## Other Application Files

### {Login}/forms.py
* Define forms for handling user input and validation

### {Login}/mixins.py
* Clear cache related to MQTT permissions after call save and delete to UserProfile

### {Login}/permissions.py
* Cache and manage user permissions, controll access to resources based on user roles

### {Login}/resources.py
* Manage import and export of data for models

### {Login}/serializers.py
* Serialize user profile data along with ambulance and hospital permissions

### {Login}/signals.py
* Maintain consistency between User/Group instances and associated UserProfile/GroupProfile instances
 
### {Login}/util.py
* Used as a utility for sending password reset emails to users

### {Login}/viewsets.py
* Provide API endpoints for managing user profiles and client instances