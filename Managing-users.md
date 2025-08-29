Contents:
- [User authentication](#user-authentication)
- [Admin users vs non-admins](#admin-vs-non-admin-users)
- [Assigning users to an event](#assigning-users-to-an-event)
- [Deactivating inactive users](#deactivating-inactive-users)

## User authentication

M2 can be run with or without user authentication. When the Django setting `SSO_ENABLED=False` is set, authentication is disabled, and the application will display event data for all events to any visitor to the site. This option is intended for use in development and test environments, where sensitive data has not been loaded into the system.

When authentication is enabled, M2 is designed to be used with an enterprise SSO system. When `SSO_ENABLED=True` is set, this should be in combination with settings specific to your organization's SSO provider. Also, when authentication is enabled, requests to the M2 API need to include an auth header as described in our [API documentation](/API.md).

## Admin vs non-admin users

The Metro2 evaluator tool has two types of users: admin and non-admin users. Both admin and non-admin users can use the Metro2 application to view Metro2 event data for events they are assigned to.

Admin users also have access to the administrator view of the Metro2 application. Admin users have the ability to:
- Create and update event records
- Assign and un-assign users to events
- Add and modify evaluator metadata
- Deactivate and re-activate users

User accounts in the tool use Django's built-in [User model](https://docs.djangoproject.com/en/4.2/ref/contrib/auth/). Admin users are assigned by setting the `is_staff` and `is_superuser` fields to `True`.

## Assigning users to an event

For each Metro2 event, administrators can choose which Metro2 users have access to view the data for that event. Users that are added to the "chosen members" list in the Metro2 administrator site for a given event will see that event on their Metro2 homepage, and will be able to view the evaluator results pages for that event. Any user who tries to access an event's data of which they aren't a member will receive an error response.

There is an exception to this rule: When M2 is being run with authentication disabled (more info above), the application will not check for authorization before displaying event data.

## Deactivating inactive users

In order to meet security requirements, M2 deactivates accounts that have not logged in within a given time period. Admin users ("privileged users") are deactivated after 45 days of inactivity. Non-admin users ("non-privileged users") are deactivated after 90 days of inactivity. The system deactivates the accounts by setting the `is_active` flag to `False` on the user model, which prevents the user from logging in. In order to re-activate them, an administrator user can update the user account in the administrator interface and reset the `is_active` flag to `True`.

This automated process only happens when authentication is enabled. When authentication is disabled, user accounts remain active indefinitely.
