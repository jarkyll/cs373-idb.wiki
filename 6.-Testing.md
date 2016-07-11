## Unit Testing

For this project, we used unit tests to ensure the integrity of our interactions with a database. To run our tests, we create a temporary database using PostgreSQL and SQLAlchemy and fill it with dummy information. Our unit tests then query this temporary database and use assertions to ensure that the behaviors are what is expected.