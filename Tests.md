## Prepare

settings/settings_db.py (uncomment):
```
'TEST_COLLATION': 'utf8_general_ci',
'TEST_CHARSET': 'utf8',
'TEST_NAME' : 'ponylib_test'
```

Allow db user access to database `ponylib_test`.

## Run

All tests:
```bash
cd src/
./manage.py test ponylib
```


Some tests, faster, without db:
```bash
cd src/
./manage.py test ponylib --settings='ponylib.settings_no_db_tests'
```