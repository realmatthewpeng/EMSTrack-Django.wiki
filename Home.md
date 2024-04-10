Welcome to the EMSTrack-Django wiki!

# Introduction

This project uses Django. As a result, it might be useful to get a brief introduction to Django before continuing. Refer to the following resources: 

* https://www.w3schools.com/django/django_intro.php


## Example Django Walkthrough

From the main EMSTrack-Django repository, we see folders such as ambulance, emstrack, equipment, and hospital. Each of these folders defines a separate Django app. An app can be thought of as an independent module that provides a specific functionality to the project. Let us take a look at the EMSTrack-Django/equipment folder as a simple example of how a Django app works. 

### /urls.py

This Python file contains the web URLs which can be served by app. In the urlpatterns array, the first entry is:
> url(r'^list$', staff_member_required(views.EquipmentAdminListView.as_view()), name='list')
>
This include a regular expression that maps to the URL https://localhost/en/equipment/list. In addition, it defines that the user must have admin permissions to access the page. Finally, it declares that the webpage should use the EquipmentAdminListView view.

### /view.py

This Python file contains the views which are displayed by the webpage, such as EquipmentAdminListView. 
> class EquipmentAdminListView(PaginationViewMixin, ListView):
> &emsp;model = Equipment
> &emsp;ordering = ['name']
>
This class tells us that the EquipmentAdminListView should have the PaginationViewMixin as well as the ListView properties. The associated model for this view is Equipment.

### /models.py

This Python file contains the models which define the properties of the app, such as Equipment. 
>class Equipment(models.Model):
>
>&emsp;name = models.CharField(_('name'), max_length=254, unique=True)
>
>&emsp;type = models.CharField(_('type'), max_length=1, choices=make_choices(EquipmentType))
>
>&emsp;default = models.CharField(_('default'), max_length=254)
>
>&emsp;def save(self, *args, **kwargs):
>
>&emsp;&emsp;\# set default value
>
>&emsp;&emsp;if not self.default:
>
>&emsp;&emsp;&emsp;self.default = EquipmentTypeDefaults[self.type]
>
>&emsp;&emsp;\# call super
>
>&emsp;&emsp;super().save(*args, **kwargs)
>
>&emsp;def \_\_str__(self):
>
>&emsp;&emsp;return "{} ({})".format(self<area>.name, self.type)
>
>&emsp;def get_absolute_url(self):
>
>&emsp;&emsp;return reverse('equipment:detail', kwargs={'pk': self<area>.id})
>
The Equipment table therefore has three fields: name, type, and default. 
