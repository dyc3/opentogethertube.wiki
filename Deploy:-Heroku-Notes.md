# Misc

Since migrating the database isn't done automatically yet, you have to run
```
heroku run "sequelize db:migrate --url \$DATABASE_URL" --env production
```
to get the database to migrate. Omitting the `--url` argument causes the command to fail for some reason.