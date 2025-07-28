Welcome to the documentation of the Conference Management System backend. Here you find some important information for development or deployment of the system. 

## Authentication & Permission Levels

As the backend stores and processes some private data, access to this data is only permitted to a limited number of users.

### Permission Levels and Corresponding Information Access

The levels are defined in `api/permissions.py` and organized in a pyramid with most users/limited access at the bottom and least users/most access to the data at the top:
1. **Admins, Organizers (Conference Managers, Secretaries General, Financial Managers):** Can access everything
2. **MUN-Directors (Schools):** Can read and change information about their School and Delegates, read data of their MUN-Directors, add new ones and delete them
3. **Participants (Delegates, MUN-Directors, Executives, Staffs, Student-Officers, Advisors):** Can edit information about themselves.
4. **General Public:** Can read information such as Issues, Forums, Conference, Member Organizations

Regarding 1: Admins are modeled as Django users with `is_superuser` set to `True`. Organizers are models as Django users with `is_staff` set to `True`. Both have access to the Django Admin interface.

### API Key Generation in Backend

## API Endpoints

## Data Schema

## Useful tutorial webpages

* [Custom Django Management Commands](https://simpleisbetterthancomplex.com/tutorial/2018/08/27/how-to-create-custom-django-management-commands.html)
* [Django Fixtures for Data Loading](https://docs.djangoproject.com/en/4.0/howto/initial-data/#providing-initial-data-with-migrations)