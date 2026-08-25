1. Log in to the database with the RDS admin credentials
2. Run the following:

Note the use of double quotes is necessary to preserve casing
```sql
CREATE USER "<YOUR_EUA>";
GRANT rds_iam to "<YOUR_EUA>";
GRANT bfd_reader_role to "<YOUR_EUA>";
GRANT paca_reader_role to "<YOUR_EUA>";
