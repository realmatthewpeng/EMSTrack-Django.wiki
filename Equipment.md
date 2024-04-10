# Equipment Documentation

## Django Configuration Files

### equipment/\_\_init__.py
* Default initialization file for Python modules (blank file).
    * See https://stackoverflow.com/questions/448271/what-is-init-py-for

### equipment/apps.py
* Configures equipment application, defines app name as 'equipment'.
    * See https://docs.djangoproject.com/en/4.2/ref/applications/#configuring-applications

## URL Mapping

### equipment/urls.py
* Lists URL patterns, mapping them to functions in views.py
* Equipment Views
    * 'list' 
        *  URL: https://localhost/en/equipment/list
        *  Page listing all exisiting equipment
    * 'create' 
        *  URL: https://localhost/en/equipment/create
        *  Page to create a new equipment
    * 'detail' 
        * Example URL: https://localhost/en/equipment/detail/1
        * Page showing details of an equipment
    * 'update' 
        *  Example URL: https://localhost/en/equipment/update/1
        *  Page to update an equipment
    * 'export-equipment' 
        *  URL: https://localhost/en/equipment/export/
        *  Download all equipment information
    *  'import-equipment'
        *  URL: https://localhost/en/equipment/import/
        *  Page to import equipment information from local
    * 'process-import-equipment' 
        *  URL: https://localhost/en/equipment/process_import/
        *  Page to process imported equipment
* Equipment Set URLs
    * 'list-set' 
        *  URL: https://localhost/en/equipment/set/list
        *  Page listing equipment sets
    * 'create-set' 
        *  URL: https://localhost/en/equipment/set/create
        *  Page to create a new equipment set
    * 'detail-set' 
        *  Example URL: https://localhost/en/equipment/set/detail/1
        *  Page showing details of an equipment set
    * 'update-set' 
        *  Example URL: https://localhost/en/equipment/set/update/1
        *  Page to update an equipment set
    * 'export-equipment-set' 
        *  URL: https://localhost/en/equipment/set/export/
        *  Download all equipment set information
    * 'import-equipment-set' 
        *  URL: https://localhost/en/equipment/set/import/
        *  Page to import equipment set information from local
    * 'process-import-equipment-set' 
        *  URL: https://localhost/en/equipment/set/process_import/
        *  Page to process imported equipment set information
* Equipment Holder URLs
    * 'update-holder'
        *  Example URL: https://localhost/en/equipment/holder/update/2
        *  Page to update equipment held by a vehicle

### equipment/views.py
* Functions that are called after navigating to URLs in urls.py to define how the webpage will be displayed
* Form Views
    * EquipmentItemInline
    * EquipmentSetInline
    * EquipmentHolderInline
* Equipment Views
    * EquipmentAdminListView
    * EquipmentAdminDetailView
    * EquipmentAdminCreateView
    * EquipmentAdminUpdateView
* Equipment Set Views
    * EquipmentSetAdminListView
    * EquipmentSetAdminDetailView
    * EquipmentSetAdminCreateView
    * EquipmentSetAdminUpdateView
* Equipment Holder Views
    * EquipmentPermissionMixin
    * EquipmentHolderUpdateView
* Equipment Import and Export Views
    * EquipmentExportView
    * EquipmentImportView
    * EquipmentProcessImportView
    * EquipmentSetExportView
    * EquipmentSetImportView
    * EquipmentSetProcessImportView
### equipment/forms.py
* Defines forms used by the Equipment views
* class EquipmentItemForm(forms.ModelForm)
* class EquipmentSetItemForm(forms.ModelForm)
* class EquipmentSetCreateForm(forms.ModelForm)
* class EquipmentSetUpdateForm(EquipmentSetCreateForm)
* class EquipmentHolderCreateForm(forms.ModelForm)
* class EquipmentHolderUpdateForm(EquipmentHolderCreateForm)

## Database Configuration

### equipment/models.py
* Defines properties of the application (database models)
* class EquipmentType(Enum)
    * Equipment can be represented using a boolean, integer, or String
* class Equipment(models.Model)
    * Equipment have a name and type
* class EquipmentSet(models.Model)
    * EquipmentSet have a name
* class EquipmentSetItem(UpdatedByModel)
    * EquipmentSetItem have a many-to-one relationship with EquipmentSet and Equipment tables
* class EquipmentHolder(models.Model)
    * EquipmentHolder have a many-to-many relationship with EquipmentSet
    * EquipmentHolder can either be hospital or ambulance
* class EquipmentItem(UpdatedByModel)
    * EquipmentItem have a many-to-one relationship with EquipmentHolder and Equipment tables

### equipment/viewsets.py
* Defines API endpoints for manipulating equipment
* See https://www.django-rest-framework.org/api-guide/viewsets/
* EquipmentItemViewSet
* EquipmentViewSet

## Other Application Files

### equipment/mixins.py
* Defines reusuable components to add additional functionalities to classes
* See https://medium.com/@bobbykboseoffice/mastering-mixins-in-django-acda05b34dd6
* EquipmentHolderCreateMixin
    * Helps with ensuring that EquipmentHolder is created correctly with all included Equipment
* EquipmentHolderUpdateMixin
    * Helps with ensuring that EquipmentHolder is updated correctly with new Equipment

### equipment/resources.py
* Defines how objects are mapped to their import and export representations and handle importing and exporting data
* See https://django-import-export.readthedocs.io/en/latest/api_resources.html
* class EquipmentResource(resources.ModelResource)
* class EquipmentSetResource(resources.ModelResource)

### equipment/serializers.py
* Allows for conversion to/from Python datatypes that work for JSON responses, important for API data calls.
* See https://www.django-rest-framework.org/api-guide/serializers/
* class EquipmentItemSerializer(serializers.ModelSerializer)
* class EquipmentSerializer(serializers.ModelSerializer)