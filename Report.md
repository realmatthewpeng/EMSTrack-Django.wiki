# Report

## Django Configuration Files

### Report/__init__.py
* Default initilization file for Django

### Report/apps.py
* Sets up application name, for INSTALLED_APPS in settings.py

## URL Mapping

### Report/urls.py
* Lists URL patterns, mapping them to functions in views.py

* `/`: Renders the `ReportIndexView` class
* `vehicle-mileage/`: Renders the `VehicleMileageReportView` class
* `vehicle-activity/`: Renders the `VehicleStatusReportView` class

### Report/views.py
* Functions that are called after navigating to URLs in urls.py

* `ReportIndexView`:
  * Renders the `report/index.html` template
  * Template displays the vehicle-milage and vehicle-activity classes
* `VehicleMileageReportView`:
  * Renders the `report/vehicle-mileage.html` template
  * Template has input option to specify date range of activity and a table that's generated, which includes mileage details of vehicles
  * Map shows vehicle activity
* `VehicleStatusReportView`:
  * Renders the `report/vehicle-activity.html` template
  * Template has input options to specify date, time range and whether to search by status or users
  * Vehicle activities is displayed based on user input