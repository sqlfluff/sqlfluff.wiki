(See [CONTRIBUTING.md](https://github.com/sqlfluff/sqlfluff/blob/main/CONTRIBUTING.md#nerdy-details) and [Contributing Dialect Changes](https://github.com/sqlfluff/sqlfluff/wiki/Contributing-Dialect-Changes) for more general advice on how to get set up.)

## Running rules tests
Using the tox environment we have set up, we can activate it:
```shell
activate
```

From there, we can run all rules tests ...
```shell
pytest test/rules/yaml_test_cases_test.py -vv
```
... or just the tests for one rule (change `AL01` to whichever rule you are working on):
```shell
pytest -vv "test/rules/yaml_test_cases_test.py" --rule_id=AL01
```
or
```shell
pytest .\test\rules\ -k RF01 -vv
```