## Modifications

The main changes brought to the source code are as follows:

`main.py`

in this file, we made changes to retrieve configuration values from environment variables and establishes a connection to a PostgreSQL database.

```python
        self.HOST = os.environ.get('HOST')
        self.TOKEN = os.environ.get('TOKEN')
        self.TICKETS = os.environ.get('TICKETS')
        self.T_MAX = os.environ.get('T_MAX')
        self.T_MIN = os.environ.get('T_MIN')
        self.DATABASE = psycopg2.connect(
            host=os.environ.get('DATABASE_HOST'),
            dbname=os.environ.get('DATABASE_DBNAME'),
            user=os.environ.get('DATABASE_USER'),
            password=os.environ.get('DATABASE_PASSWORD')
        )
```

`test.py`

In this file, we added a test to verify that the send_event_to_database() method of the Main class correctly performs the database operation by executing the SQL query with the provided timestamp and event values and committing the changes. The mocking ensures that the actual database connection and cursor are not used during the test, making it independent of the database's actual state.

`test_check_variables.py`

The test case added in this file verifies that a set of specific environment variables exists and has non-empty values. It ensures that these variables, which are considered mandatory, are properly configured for the application to function correctly. If any of the variables are missing or have empty values, the test will send an error message.




