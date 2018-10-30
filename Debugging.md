Welcome to the subscriptionFeature wiki!

# Debugging hints

## Migrations

_File "/Users/alex/Desktop/Repositories/subscription/lib/python2.7/site-packages/django/db/models/query.py", line 53, in __iter__
    results = compiler.execute_sql(chunked_fetch=self.chunked_fetch)
  File "/Users/alex/Desktop/Repositories/subscription/lib/python2.7/site-packages/django/db/models/sql/compiler.py", line 899, in execute_sql_

**raise original_exception**    
**django.db.utils.OperationalError: no such table: memberships_usermembership**

`python manage.py migrate --run-syncdb`
