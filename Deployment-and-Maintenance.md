# Deployment and Maintenance

Use the installation documentation as the authoritative source for production
deployment steps. Review the settings and database requirements for the
environment before exposing the application to users.

## Guides

- [Installation](https://django-crm-admin.readthedocs.io/en/latest/installation/)
- [Configuration](https://django-crm-admin.readthedocs.io/en/latest/django_crm_settings/)
- [Starting CRM](https://django-crm-admin.readthedocs.io/en/latest/start_crm/)
- [Updating Django-CRM](https://django-crm-admin.readthedocs.io/en/latest/updating_crm_software/)

## Operational checklist

- Use a production database supported by the project; SQLite is intended for
  initial evaluation.
- Configure email and administrator contacts where required by the deployment.
- Keep the application and its dependencies updated.
- Preserve database backups and verify a restore procedure according to local
  operations policy.

The exact server, backup, and monitoring configuration is deployment-specific;
follow the organization's operational and security policies.
