ambulance/__init__.py
* Nothing here, initialization purposes

ambulance/admin.py
* For customizing how models are shown on the admin interface, registering classes

ambulance/apps.py
* Configuring application and setup code. Also sets the application name to ‘Ambulance’ Importing signals with ready method which means these signals will be connected when the application starts up to handle events.

ambulance/forms.py
* Defines forms for creating/updating instance of ‘Ambulance’, ‘Location’, and ‘Call’ models within application. Contains custom widgets for geographic points and has timestamp logic for field modifications.

ambulance/models.py
* class AmbulanceOnline(Enum) defines online status of ambulance
* class AmbulanceStatus(Enum) defines status of ambulance (unknown, at incident, etc.)
* class AmbulanceCapability(Enum) defines level of ambulance (basic, advanced, etc.)
* class Ambulance(PublishMixin, UpdatedByModel) model has fields (identifier, capability, status, location, orientation, timestamp, active status) + custom methods for saving, publishing and obtaining
* class AmbulanceUpdate(UpdatedByHistoryModel) is used to track updates to instances of ambulances
* class CallPriority(Enum) defines the priority
* class CallStatus(Enum) defines status
* class Call(PublishMixin, UpdatedByModel) model has fields (status, details, priority, priority code, radio code, SMS notification, timestamps) + custom methods for saving, publishing, and obtaining
* class CallNote(PublishMixin, UpdatedByModel) is notes associated with calls
* class AmbulanceCallStatus(Enum) defines status of ambulance call
* class AmbulanceCall(PublishMixin, UpdatedByModel) has fields (statis, associate call + ambulance, timestamps) + custom methods for saving, publishing, and obtaining
* class AmbulanceCallHistory(UpdatedByHistoryModel) tracks the changes to ambulance calls
* class Patient(PublishMixin, models.Model) defines patient information, might be expanded in future
* class LocationType(Enum) defines type of location
* class Location(AddressModel, UpdatedByModel) defines geographic location, has fields (name, type, address) + custom methods 
* class WaypointStatus(Enum) defines the status of a waypoint
* class Waypoint(PublishMixin, UpdatedByModel) defines a waypoint that is associated with an ambulance call, has fields (order, status, associate dcall, location, timestamps) + custom methods for saving, publishing, and obtaining
* class WaypointHistory(UpdatedByModel) tracks changes to waypoint instances
* class Region(models.Model) defines geographic location

ambulance/permissions.py
* Handles permissions for ‘Call’ model in ambulance application, custom permissions 

ambulance/resources.py
* Defines resources classes for exporting data of Django models (Ambulance, CallRadioCode, CallPriorityCode, CallPriorityClassification). Each having specific models, fields, and export order.

ambulance/serializers.py
* Allows for conversion to/from Python datatypes that work for JSON responses, important for API data calls.

ambulance/signals.py
* Signal handler to allow senders to notify receivers of actions- more specifically responses between Call model and User model for sms notification.

ambulance/urls.py
* Defines the URL patterns for the web application of the project and manages ambulances, locations, calls, radio codes, priority codes, and priority classifications.

ambulance/views.py
* Ambulance Views
    * AmbulancePermissionMixin: properties for ambulance permission
    * AmbulanceDetailView: displays details of a specific ambulance
    * AmbulanceListView: display ambulances
    * AmbulanceCreateView: make a new ambulance
    * AmbulanceUpdateView: update existing ambulance
* AmbulanceMap View
    * Creates a map for ambulances and provides context
* Location Views
    * LocationAdminListView: displays locations
    * LocationAdminDetailView: displays details of a specific location
    * LocationAdminCreateView: make new location
    * LocationAdminUpdateView: update existing location
* Calls Views
    * CallListView: displays calls
    * CallDetailView: displays details of a specific call
    * CallAbortView: aborts call and redirect to call list
* RadioCode View
    * Listing, importing, exporting
* PriorityCode View
    * Listing, importing, exporting
* Ambulance Import and Export Views
    * Importing and exporting ambulance data
* CallPriorityClassification Views
    * Listing, impoirting, exporting

ambulance/viewsets.py
* Defining viewsets for handling resources using Django REST Framework
* AmbulanceEquipmentItemViewSet: handles operations related to ambulance equipment
* AmbulancePageNumberPagination and AmbulanceLimitOffsetPagination: defines custom pagination for ambulance-related views
* AmbulanceViewSet: listing, retrieving, creating, updating ambulances + custom actions (retrieving active calls) + bulk retrieval and update of ambulance updates
* LocationViewSet: operations for locations, specifically listing locations
* LocationTypeViewSet: Similar to LocationViewSet but filters locations based on a specified type
* CallViewSet:  emergency calls operations. ( listing, retrieving, creating, updating)  + custom actions (aborting, summarizing, and SMS notifications)
* AmbulanceCallWaypointViewSet: manages waypoints associated with ambulance calls (listing, retrieving, creating, updating)
* CallNoteViewSet: notes related to emergency calls.
* CallPriorityViewSet: priority codes for emergency calls
* CallRadioViewSet: radio codes for emergency calls
ambulance/tests
* Written tests for ambulances, call api, call waypoint api, calls, and locations
