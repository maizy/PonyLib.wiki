## Prepare

**TODO**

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