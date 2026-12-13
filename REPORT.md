# HW 6

сначала запустила unit тесты. после этого исправила первые ошибки, чтобы код хотя бы запускался и работал

Account.py
    1. добавила import random
    2. изменены начальные значения переменных
    ```
    self._private_key = [""] * 256
    self.active_session: Optional[int] = None
    ```
    3. добавлен явный возврат
    ```
    def get_active_session(self) -> Optional[int]:
    ```

AccountManager.py
    1. добавлено явное условие в login + register что hashed не None
        ```
        if hashed is None:
            self.register_exception(OperationException(OperationResponse(code=OperationResponse.NULL_ARGUMENT)))
            return None
        ```
    2. исправлено значение при регистрации ошибки
        ```
        self.register_exception(OperationException(OperationResponse.INCORRECT_RESPONSE))
        ```
    3. исправлена ошибка при передаче параметра
        ```
        active_session = account.get_active_session()
        if active_session is None:
            return OperationResponse(code=OperationResponse.NOT_LOGGED)
        ```
    4. возвращает список, а не Sequence
        ```
        def get_exceptions(self) -> list[OperationException]:
        ```

## black

дальше была проверка форматирования

```
python -m black --check --diff .
```
исправила с помощью
```
python -m black .
```
и вот что в итоге
```
python -m black .               
>> 
reformatted C:\Users\Admin\HseProjects\SoftQualAssurance\hw6_last\okit\src\ru\hse\Account.py
reformatted C:\Users\Admin\HseProjects\SoftQualAssurance\hw6_last\okit\src\ru\hse\IAccountDataSource.py
reformatted C:\Users\Admin\HseProjects\SoftQualAssurance\hw6_last\okit\src\ru\hse\client\ApiClient.py
reformatted C:\Users\Admin\HseProjects\SoftQualAssurance\hw6_last\okit\src\ru\hse\IAuthorizationSource.py
reformatted C:\Users\Admin\HseProjects\SoftQualAssurance\hw6_last\okit\src\ru\hse\OperationException.py
reformatted C:\Users\Admin\HseProjects\SoftQualAssurance\hw6_last\okit\src\ru\hse\client\Client.py
reformatted C:\Users\Admin\HseProjects\SoftQualAssurance\hw6_last\okit\tests\ru\hse\client\TestServerClientSystem.py
reformatted C:\Users\Admin\HseProjects\SoftQualAssurance\hw6_last\okit\src\ru\hse\client\AccountManager.py
reformatted C:\Users\Admin\HseProjects\SoftQualAssurance\hw6_last\okit\src\ru\hse\OperationResponse.py
reformatted C:\Users\Admin\HseProjects\SoftQualAssurance\hw6_last\okit\tests\ru\hse\client\TestServerlessAccountModuleData.py
reformatted C:\Users\Admin\HseProjects\SoftQualAssurance\hw6_last\okit\tests\ru\hse\client\TestServerlessClientIntegrationAuth.py
reformatted C:\Users\Admin\HseProjects\SoftQualAssurance\hw6_last\okit\tests\ru\hse\client\TestServerlessAccountManagerAuth.py
reformatted C:\Users\Admin\HseProjects\SoftQualAssurance\hw6_last\okit\tests\ru\hse\client\TestServerlessClientIntegrationData.py

All done! ✨ 🍰 ✨
13 files reformatted, 3 files left unchanged.

python -m black --check --diff .
All done! ✨ 🍰 ✨
16 files would be left unchanged.
```

## flake8

теперь flake8

```
python -m pip install flake8
python -m flake8 src --extend-ignore=CCR001
```
вывод
```
src\ru\hse\OperationResponse.py:3:1: F401 'typing.Optional' imported but unused
src\ru\hse\OperationResponse.py:3:1: F401 'typing.Union' imported but unused
src\ru\hse\OperationResponse.py:5:1: F401 'javaobj' imported but unused
src\ru\hse\OperationResponse.py:9:1: F401 'javaobj.v2.transformers.JavaInt' imported but unused
src\ru\hse\OperationResponse.py:61:40: E203 whitespace before ':'
src\ru\hse\OperationResponse.py:65:66: E203 whitespace before ':'
src\ru\hse\OperationResponse.py:68:71: E203 whitespace before ':'
src\ru\hse\OperationResponse.py:71:82: E203 whitespace before ':'
src\ru\hse\client\AccountManager.py:1:1: F401 'atexit' imported but unused
src\ru\hse\client\AccountManager.py:2:1: F401 'threading' imported but unused
src\ru\hse\client\AccountManager.py:4:1: F401 'collections' imported but unused
src\ru\hse\client\AccountManager.py:5:1: F401 'typing.Dict' imported but unused
src\ru\hse\client\AccountManager.py:14:1: F811 redefinition of unused 'Lock' from line 3
src\ru\hse\client\AccountManager.py:15:1: F401 'typing.Collection' imported but unused
src\ru\hse\client\ApiClient.py:1:1: F401 'contextlib.closing' imported but unused
src\ru\hse\client\ApiClient.py:2:1: F401 'urllib.parse.urlencode' imported but unused
```


также добавила .flake8 в корень, чтобы была совместимость с black
```
[flake8]
max-line-length = 88
extend-ignore = CCR001, E203, N999
```

фиксила с помощью ruff, так как он сам умеет удалять неиспользуемые импорты
```
python -m pip install ruff
python -m ruff check src --fix
```

```
> python -m pip install ruff
>> python -m ruff check src --fix
Collecting ruff
  Downloading ruff-0.17.7-py3-none-win_amd64.whl.metadata (21 kB)
Downloading ruff-0.17.7-py3-none-win_amd64.whl (10.5 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 10.5/10.5 MB 2.2 MB/s  0:00:04
Installing collected packages: ruff
Successfully installed ruff-0.17.7

[notice] A new release of pip is available: 25.3 -> 26.3.1
[notice] To update, run: python.exe -m pip install --upgrade pip
N999 Invalid module name: 'Account'
--> src\ru\hse\Account.py:1:1

SIM102 Use a single `if` statement instead of nested `if` statements
  --> src\ru\hse\Account.py:42:9
   |
40 |           elif response.code == OperationResponse.UNDEFINED_ERROR:
41 |               return response
42 | /         elif response.code == OperationResponse.SUCCEED:
43 | |             if isinstance(response.body, float):
   | |________________________________________________^
44 |                   return OperationResponse(OperationResponse.SUCCEED, response.body)
   |
help: Combine `if` statements using `and`

SIM102 Use a single `if` statement instead of nested `if` statements
  --> src\ru\hse\Account.py:62:9
   |
60 |           elif response.code == OperationResponse.UNDEFINED_ERROR:
61 |               return response
62 | /         elif response.code == OperationResponse.SUCCEED:
63 | |             if isinstance(response.body, float):
   | |________________________________________________^
64 |                   return OperationResponse(OperationResponse.SUCCEED, response.body)
   |
help: Combine `if` statements using `and`

SIM102 Use a single `if` statement instead of nested `if` statements
  --> src\ru\hse\Account.py:83:9
   |
81 |           elif response.code == OperationResponse.UNDEFINED_ERROR:
82 |               return response
83 | /         elif response.code == OperationResponse.SUCCEED:
84 | |             if isinstance(response.body, float):
   | |________________________________________________^
85 |                   return OperationResponse(OperationResponse.SUCCEED, response.body)
   |
help: Combine `if` statements using `and`

N999 Invalid module name: 'IAccountDataSource'
--> src\ru\hse\IAccountDataSource.py:1:1

N999 Invalid module name: 'IAuthorizationSource'
--> src\ru\hse\IAuthorizationSource.py:1:1

N999 Invalid module name: 'OperationException'
--> src\ru\hse\OperationException.py:1:1

N999 Invalid module name: 'OperationResponse'
--> src\ru\hse\OperationResponse.py:1:1

S110 `try`-`except`-`pass` detected, consider logging the exception
  --> src\ru\hse\OperationResponse.py:75:9
   |
73 |               if code >= 0:
74 |                   return OperationResponse(code, None)
75 | /         except (ValueError, Exception):
76 | |             pass
   | |________________^
77 |
78 |           return OperationResponse(cls.UNDEFINED_ERROR, string)
   |

BLE001 Do not catch blind exception: `Exception`
  --> src\ru\hse\OperationResponse.py:75:29
   |
73 |             if code >= 0:
74 |                 return OperationResponse(code, None)
75 |         except (ValueError, Exception):
   |                             ^^^^^^^^^
76 |             pass
   |

BLE001 Do not catch blind exception: `Exception`
   --> src\ru\hse\OperationResponse.py:110:16
    |
108 |             serialized = pickle.dumps(obj)
109 |             return base64.b64encode(serialized).decode("utf-8")
110 |         except Exception as e:
    |                ^^^^^^^^^
111 |             raise RuntimeError(f"Serialization error: {e}")
    |

BLE001 Do not catch blind exception: `Exception`
   --> src\ru\hse\OperationResponse.py:126:16
    |
124 |             java_obj = load(file_like)
125 |             return java_obj.value
126 |         except Exception as e:
    |                ^^^^^^^^^
127 |             raise RuntimeError(f"Deserialization error: {e}")
    |

N999 Invalid module name: 'AccountManager'
--> src\ru\hse\client\AccountManager.py:1:1

N999 Invalid module name: 'ApiClient'
--> src\ru\hse\client\ApiClient.py:1:1

BLE001 Do not catch blind exception: `Exception`
  --> src\ru\hse\client\ApiClient.py:32:16
   |
30 |         except requests.ConnectionError as ce:
31 |             return OperationResponse(OperationResponse.CONNECTION_ERROR, str(ce))
32 |         except Exception as e:
   |                ^^^^^^^^^
33 |             return OperationResponse(OperationResponse.UNDEFINED_ERROR, str(e))
   |

BLE001 Do not catch blind exception: `Exception`
  --> src\ru\hse\client\ApiClient.py:49:16
   |
47 |         except requests.ConnectionError as ce:
48 |             return OperationResponse(OperationResponse.CONNECTION_ERROR, str(ce))
49 |         except Exception as e:
   |                ^^^^^^^^^
50 |             return OperationResponse(OperationResponse.UNDEFINED_ERROR, str(e))
   |

BLE001 Do not catch blind exception: `Exception`
  --> src\ru\hse\client\ApiClient.py:65:16
   |
63 |         except requests.ConnectionError as ce:
64 |             return OperationResponse(OperationResponse.CONNECTION_ERROR, str(ce))
65 |         except Exception as e:
   |                ^^^^^^^^^
66 |             return OperationResponse(OperationResponse.UNDEFINED_ERROR, str(e))
   |

BLE001 Do not catch blind exception: `Exception`
  --> src\ru\hse\client\ApiClient.py:79:16
   |
77 |         except requests.ConnectionError as ce:
78 |             return OperationResponse(OperationResponse.CONNECTION_ERROR, str(ce))
79 |         except Exception as e:
   |                ^^^^^^^^^
80 |             return OperationResponse(OperationResponse.UNDEFINED_ERROR, str(e))
   |

BLE001 Do not catch blind exception: `Exception`
   --> src\ru\hse\client\ApiClient.py:102:16
    |
100 |         except requests.ConnectionError as ce:
101 |             return OperationResponse(OperationResponse.CONNECTION_ERROR, str(ce))
102 |         except Exception as e:
    |                ^^^^^^^^^
103 |             return OperationResponse(OperationResponse.UNDEFINED_ERROR, str(e))
    |

BLE001 Do not catch blind exception: `Exception`
   --> src\ru\hse\client\ApiClient.py:117:16
    |
115 |         except requests.ConnectionError as ce:
116 |             return OperationResponse(OperationResponse.CONNECTION_ERROR, str(ce))
117 |         except Exception as e:
    |                ^^^^^^^^^
118 |             return OperationResponse(OperationResponse.UNDEFINED_ERROR, str(e))
    |

N999 Invalid module name: 'Client'
--> src\ru\hse\client\Client.py:1:1

Found 50 errors (29 fixed, 21 remaining).
```

после  этого создала ruff.toml и добавила исключение : игнорировать регистр имен полей для совместимости с тестами, а еще в файле .flake8 сделала ислючение для ошибок pep8 когда ставится пробел перед ':'

```
[lint]
extend-ignore = ["N999"]
```

'''
[flake8]
max-line-length = 88
extend-ignore = CCR001, E203, N999
'''

также запустила `python -m ruff format src` чтобы пофиксить ошибки слишком длинной строки, лишнего пробела или отсутствия пустой строки в конце файла

остальное исправляла руками, в частности несколько уровней if и отлов Exception вместо конкретных ошибок

в итоге:
```
 python -m ruff check src --fix
All checks passed!
python -m flake8 src --extend-ignore=CCR001
*и тут пустая строка*
```

## flake8-cognitive-complexity

затем запустила проверку когнитивной сложности

```
python -m pip install flake8-cognitive-complexity
python -m flake8 src --select=CCR001 --max-cognitive-complexity=7
```

и она на удивление прошла...

![alt text](image.png)

## pyrefly

дальше запускала проверки статического анализатора типов

```
pip install pyrefly
pyrefly init
pyrefly check
```

вот такие ошибки нашлись

```
> pyrefly check      
 INFO Checking project configured at `C:\Users\Admin\HseProjects\SoftQualAssurance\hw6_last\okit\pyrefly.toml`
ERROR Cannot index into `Collection[OperationException]` [bad-index]
  --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:57:19
   |
57 |             exc = exceptions[0]
   |                   ^^^^^^^^^^^^^
  Object of class `Collection` has no attribute `__getitem__`
ERROR Cannot index into `Collection[OperationException]` [bad-index]
  --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:88:15
   |
88 |         exc = exceptions[0] if exceptions else None
   |               ^^^^^^^^^^^^^
  Object of class `Collection` has no attribute `__getitem__`
ERROR Cannot index into `Collection[OperationException]` [bad-index]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:116:15
    |
116 |         exc = exceptions[-1] if exceptions else None  # Последний exception после повторного вызова login
    |               ^^^^^^^^^^^^^^
  Object of class `Collection` has no attribute `__getitem__`
ERROR Argument `Account | None` is not assignable to parameter `account` with type `Account` in function `ru.hse.client.AccountManager.AccountManager.logout` [bad-argument-type]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:145:48
    |
145 |         logout_result = account_manager.logout(account)
    |                                                ^^^^^^^
  The declared type does not allow `None`. Consider narrowing the value with an `is not None` check.
ERROR Argument `Account | None` is not assignable to parameter `account` with type `Account` in function `ru.hse.client.AccountManager.AccountManager.logout` [bad-argument-type]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:169:48
    |
169 |         logout_result = account_manager.logout(account)
    |                                                ^^^^^^^
  The declared type does not allow `None`. Consider narrowing the value with an `is not None` check.
ERROR Cannot index into `Collection[OperationException]` [bad-index]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:170:15
    |
170 |         exc = account_manager.get_exceptions()[0]
    |               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  Object of class `Collection` has no attribute `__getitem__`
ERROR Argument `Account | None` is not assignable to parameter `account` with type `Account` in function `ru.hse.client.AccountManager.AccountManager.logout` [bad-argument-type]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:195:32
    |
195 |         account_manager.logout(account)  # First logout call
    |                                ^^^^^^^
  The declared type does not allow `None`. Consider narrowing the value with an `is not None` check.
ERROR Argument `Account | None` is not assignable to parameter `account` with type `Account` in function `ru.hse.client.AccountManager.AccountManager.logout` [bad-argument-type]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:198:48
    |
198 |         logout_result = account_manager.logout(account)  # Second logout attempt
    |                                                ^^^^^^^
  The declared type does not allow `None`. Consider narrowing the value with an `is not None` check.
ERROR Cannot index into `Collection[OperationException]` [bad-index]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:199:15
    |
199 |         exc = account_manager.get_exceptions()[0]
    |               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  Object of class `Collection` has no attribute `__getitem__`
ERROR Argument `None` is not assignable to parameter `serv` with type `IAuthorizationSource` in function `ru.hse.client.AccountManager.AccountManager.__init__` [bad-argument-type]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:217:28
    |
217 |             AccountManager(None, self.data_source)
    |                            ^^^^
ERROR Argument `None` is not assignable to parameter `server_accounts_data` with type `IAccountDataSource` in function `ru.hse.client.AccountManager.AccountManager.__init__` [bad-argument-type]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:232:46
    |
232 |             AccountManager(self.auth_source, None)
    |                                              ^^^^
ERROR Argument `None` is not assignable to parameter `serv` with type `IAuthorizationSource` in function `ru.hse.client.AccountManager.AccountManager.__init__` [bad-argument-type]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:247:28
    |
247 |             AccountManager(None, None)
    |                            ^^^^
ERROR Argument `None` is not assignable to parameter `server_accounts_data` with type `IAccountDataSource` in function `ru.hse.client.AccountManager.AccountManager.__init__` [bad-argument-type]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:247:34
    |
247 |             AccountManager(None, None)
    |                                  ^^^^
ERROR Argument `None` is not assignable to parameter `login` with type `str` in function `ru.hse.client.AccountManager.AccountManager.login` [bad-argument-type]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:264:41
    |
264 |         account = account_manager.login(None, "password")
    |                                         ^^^^
ERROR Cannot index into `Collection[OperationException]` [bad-index]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:266:15
    |
266 |         exc = exceptions[0] if exceptions else None
    |               ^^^^^^^^^^^^^
  Object of class `Collection` has no attribute `__getitem__`
ERROR Object of class `NoneType` has no attribute `response` [missing-attribute]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:272:16
    |
272 |         assert exc.response is not None, \
    |                ^^^^^^^^^^^^
ERROR Argument `None` is not assignable to parameter `password` with type `str` in function `ru.hse.client.AccountManager.AccountManager.login` [bad-argument-type]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:285:50
    |
285 |         account = account_manager.login("user1", None)
    |                                                  ^^^^
ERROR Cannot index into `Collection[OperationException]` [bad-index]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:287:15
    |
287 |         exc = exceptions[0] if exceptions else None
    |               ^^^^^^^^^^^^^
  Object of class `Collection` has no attribute `__getitem__`
ERROR Object of class `NoneType` has no attribute `response` [missing-attribute]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:292:16
    |
292 |         assert exc.response is not None, "Exception response is null after login call with second null argument"
    |                ^^^^^^^^^^^^
ERROR Argument `None` is not assignable to parameter `account` with type `Account` in function `ru.hse.client.AccountManager.AccountManager.logout` [bad-argument-type]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:302:48
    |
302 |         logout_result = account_manager.logout(None)
    |                                                ^^^^
ERROR Cannot index into `Collection[OperationException]` [bad-index]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:304:15
    |
304 |         exc = exceptions[0] if exceptions else None
    |               ^^^^^^^^^^^^^
  Object of class `Collection` has no attribute `__getitem__`
ERROR Object of class `NoneType` has no attribute `response` [missing-attribute]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:309:16
    |
309 |         assert exc.response is not None, "Exception response is null after logout call with null argument"
    |                ^^^^^^^^^^^^
ERROR Object of class `NoneType` has no attribute `active_session` [missing-attribute]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:330:9
    |
330 |         account.active_session = incorrect_session  # assuming activeSession is named as active_session in Python
    |         ^^^^^^^^^^^^^^^^^^^^^^
ERROR Argument `Account | None` is not assignable to parameter `account` with type `Account` in function `ru.hse.client.AccountManager.AccountManager.logout` [bad-argument-type]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:333:48
    |
333 |         logout_result = account_manager.logout(account)
    |                                                ^^^^^^^
  The declared type does not allow `None`. Consider narrowing the value with an `is not None` check.
ERROR Cannot index into `Collection[OperationException]` [bad-index]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:335:15
    |
335 |         exc = exceptions[0] if exceptions else None
    |               ^^^^^^^^^^^^^
  Object of class `Collection` has no attribute `__getitem__`
ERROR Object of class `NoneType` has no attribute `response` [missing-attribute]
   --> tests\ru\hse\client\TestServerlessAccountManagerAuth.py:340:16
    |
340 |         assert exc.response is not None, "Exception response is null for logout call with server answer INCORRECT SESSION"
    |                ^^^^^^^^^^^^
ERROR Object of class `Account` has no attribute `activeSession` [missing-attribute]
   --> tests\ru\hse\client\TestServerlessClientIntegrationAuth.py:148:9
    |
148 |         a.activeSession = session_id
    |         ^^^^^^^^^^^^^^^
ERROR Expected a callable, got `str` [not-callable]
   --> src\ru\hse\OperationResponse.py:103:20
    |
103 |             return sb()
    |                    ^^
ERROR Instance method `helper_function` must accept the instance as its first positional parameter [bad-function-definition]
   --> src\ru\hse\OperationResponse.py:114:9
    |
114 |     def helper_function():
    |         ^^^^^^^^^^^^^^^
 WARN Cannot find type stubs for module `requests` [untyped-import]
 --> src\ru\hse\client\ApiClient.py:5:8
  |
5 | import requests
  |        ^^^^^^^^
  Hint: install the `types-requests` package
ERROR Could not find name `timeout` [unknown-name]
  --> src\ru\hse\client\ApiClient.py:31:16
   |
31 |             if timeout == -999:
   |                ^^^^^^^
ERROR Argument `Literal['5']` is not assignable to parameter `seconds` with type `SupportsIndex | float` in function `time.sleep` [bad-argument-type]
  --> src\ru\hse\client\ApiClient.py:33:28
   |
33 |                 time.sleep("5")
   |                            ^^^
  Protocol `SupportsIndex` requires attribute `__index__`
ERROR Class member `ApiClient.deposit` overrides parent class `IAccountDataSource` in an inconsistent manner [bad-override-param-name]
  --> src\ru\hse\client\ApiClient.py:41:9
   |
41 |     def deposit(self, login, session, amount):
   |         ^^^^^^^
  Got parameter name `amount`, expected `balance`
ERROR Cannot index into `Collection[OperationException]` [bad-index]
  --> src\ru\hse\client\Client.py:23:19
   |
23 |             exs = self.account_manager.get_exceptions()[size:]
   |                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  Object of class `Collection` has no attribute `__getitem__`
ERROR Cannot index into `Collection[OperationException]` [bad-index]
  --> src\ru\hse\client\Client.py:40:19
   |
40 |             exs = self.account_manager.get_exceptions()[size:]
   |                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  Object of class `Collection` has no attribute `__getitem__`
ERROR Cannot index into `Collection[OperationException]` [bad-index]
  --> src\ru\hse\client\Client.py:58:19
   |
58 |             exs = self.account_manager.get_exceptions()[size:]
   |                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  Object of class `Collection` has no attribute `__getitem__`
 INFO 35 errors (1 warning)
```

собственно тут 3 основных типа ошибок типизации:
    1. проблема с индексацией. чтобы пофиксить, исправила тип возвращаемого значения в get_exceptions()
    2. передача параметра, который может быть None, в метод который не допускает None (например logout в AccountManager). чтобы исправить добавила | None в тип входного параметра
    3. отсутствие assert-ов на не равенство None в тестах. добавила необходимые assert-ы

## vulture

```
pip install vulture
vulture src tests --make-whitelist > vulture_whitelist.py
```

вывод до исправлений находится в vulture_whitelist.py. отдельно посмотрим на те моменты, в которых vulture почти уверен (confidence = 80%)

```
vulture src tests vulture_whitelist.py --min-confidence 80
```

```
src\ru\hse\Account.py:60: unreachable code after 'return' (100% confidence)
src\ru\hse\client\ApiClient.py:30: unreachable code after 'try' (100% confidence)
src\ru\hse\client\ApiClient.py:51: unreachable code after 'try' (100% confidence)
src\ru\hse\client\ApiClient.py:71: unreachable code after 'try' (100% confidence)
src\ru\hse\client\ApiClient.py:89: unreachable code after 'try' (100% confidence)
src\ru\hse\client\ApiClient.py:97: unused variable 'retry_count' (100% confidence)
src\ru\hse\client\ApiClient.py:116: unreachable code after 'try' (100% confidence)
src\ru\hse\IAuthorizationSource.py:20: unused variable 'retry_count' (100% confidence)
src\ru\hse\OperationResponse.py:71: unsatisfiable 'if' condition (100% confidence)
src\ru\hse\OperationResponse.py:119: unreachable code after 'return' (100% confidence)
```

после:
- убрала недостижимый код из методов withdraw, deposit, get_balance, register, который по невнимательности добавила при исправлении except Exception
- чтобы сохранить полиморфизм, сделаем `_ = retry_count`. на мой взгляд, интерфейс лучше не менять, так как в реальном проекте для него может быть написана еще одна реализация. решая ошибку с неиспользуемой переменной в одном классе мы сделаем все другие классы реализующие этот интерфейс неподходящими
- убрала бессмысленное условие if False
- убрала print после return в OperationResponce

все остальные замечания с меньшей долей уверенности добавлены в vulture_whitelist.py. после этого добавила также vulture_whitelist.py в игнор в pyrefly.toml


## bandit

смотрим на уязвимости

```
bandit -r src
```

вывод:

```
[main]  INFO    profile include tests: None
[main]  INFO    profile exclude tests: None
[main]  INFO    cli include tests: None
[main]  INFO    cli exclude tests: None
[main]  INFO    running on Python 3.14.3
Run started:2026-12-12 18:24:09.392839+00:00

Test results:
>> Issue: [B311:blacklist] Standard pseudo-random generators are not suitable for security/cryptographic purposes.
   Severity: Low   Confidence: High
   CWE: CWE-330 (https://cwe.mitre.org/data/definitions/330.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_calls.html#b311-random
   Location: src\ru\hse\Account.py:14:12
13
14              r = random.Random(hash(login))
15              for i in range(len(self._private_key)):

--------------------------------------------------
>> Issue: [B403:blacklist] Consider possible security implications associated with pickle module.
   Severity: Low   Confidence: High
   CWE: CWE-502 (https://cwe.mitre.org/data/definitions/502.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b403-import-pickle
   Location: src\ru\hse\OperationResponse.py:3:0
2       import binascii
3       import pickle
4       import struct

--------------------------------------------------
>> Issue: [B107:hardcoded_password_default] Possible hardcoded password: ''
   Severity: Low   Confidence: Medium
   CWE: CWE-259 (https://cwe.mitre.org/data/definitions/259.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b107_hardcoded_password_default.html
   Location: src\ru\hse\client\AccountManager.py:33:4
32          @staticmethod
33          def get_encoded_password(password: str = "") -> str | None:
34              return f"encoded_{password}" if password else None
35

--------------------------------------------------
>> Issue: [B101:assert_used] Use of assert detected. The enclosed code will be removed when compiling to optimised byte code.
   Severity: Low   Confidence: High
   CWE: CWE-703 (https://cwe.mitre.org/data/definitions/703.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b101_assert_used.html
   Location: src\ru\hse\client\AccountManager.py:147:8
146         def call_register(self, login: str, password: str) -> OperationResponse:
147             assert self.server_auth_data is not None
148             response = self.server_auth_data.register(login, password)

--------------------------------------------------
>> Issue: [B101:assert_used] Use of assert detected. The enclosed code will be removed when compiling to optimised byte code.
   Severity: Low   Confidence: High
   CWE: CWE-703 (https://cwe.mitre.org/data/definitions/703.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b101_assert_used.html
   Location: src\ru\hse\client\AccountManager.py:173:8
172         def call_login(self, login: str, password: str) -> OperationResponse:
173             assert self.server_auth_data is not None
174             response = self.server_auth_data.login(login, password)

--------------------------------------------------
>> Issue: [B101:assert_used] Use of assert detected. The enclosed code will be removed when compiling to optimised byte code.
   Severity: Low   Confidence: High
   CWE: CWE-703 (https://cwe.mitre.org/data/definitions/703.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b101_assert_used.html
   Location: src\ru\hse\client\AccountManager.py:200:8
199         def call_logout(self, account: Account | None) -> OperationResponse:
200             assert self.server_auth_data is not None
201             if account is None:

--------------------------------------------------
>> Issue: [B404:blacklist] Consider possible security implications associated with the subprocess module.
   Severity: Low   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/blacklists/blacklist_imports.html#b404-import-subprocess
   Location: src\ru\hse\client\ApiClient.py:1:0
1       import subprocess
2
3       import requests

--------------------------------------------------
>> Issue: [B113:request_without_timeout] Call to requests without timeout
   Severity: Medium   Confidence: Low
   CWE: CWE-400 (https://cwe.mitre.org/data/definitions/400.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b113_request_without_timeout.html
   Location: src\ru\hse\client\ApiClient.py:19:23
18              try:
19                  response = requests.post(
20                      f"{self.connection_uri}/account/withdraw",
21                      json=json_body,
22                      headers=headers,
23                  )
24                  response.raise_for_status()

--------------------------------------------------
>> Issue: [B501:request_with_no_cert_validation] Call to requests with verify=False disabling SSL certificate checks, security issue.
   Severity: High   Confidence: High
   CWE: CWE-295 (https://cwe.mitre.org/data/definitions/295.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b501_request_with_no_cert_validation.html
   Location: src\ru\hse\client\ApiClient.py:39:23
38                      headers=headers,
39                      verify=False,
40                  )
41                  response.raise_for_status()
42                  return OperationResponse.from_string(response.text)
43              except requests.ConnectionError as ce:
44                  return OperationResponse(OperationResponse.CONNECTION_ERROR, str(ce))
45              except (requests.RequestException, ValueError, RuntimeError) as e:

--------------------------------------------------
>> Issue: [B113:request_without_timeout] Call to requests without timeout
   Severity: Medium   Confidence: Low
   CWE: CWE-400 (https://cwe.mitre.org/data/definitions/400.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b113_request_without_timeout.html
   Location: src\ru\hse\client\ApiClient.py:35:23
34              try:
35                  response = requests.post(
36                      f"{self.connection_uri}/account/deposit",
37                      json=json_body,
38                      headers=headers,
39                      verify=False,
40                  )
41                  response.raise_for_status()

--------------------------------------------------
>> Issue: [B113:request_without_timeout] Call to requests without timeout
   Severity: Medium   Confidence: Low
   CWE: CWE-400 (https://cwe.mitre.org/data/definitions/400.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b113_request_without_timeout.html
   Location: src\ru\hse\client\ApiClient.py:52:23
51              try:
52                  response = requests.post(
53                      f"{self.connection_uri}/account/balance",
54                      json=json_body,
55                      headers=headers,
56                  )
57                  response.raise_for_status()

--------------------------------------------------
>> Issue: [B113:request_without_timeout] Call to requests without timeout
   Severity: Medium   Confidence: Low
   CWE: CWE-400 (https://cwe.mitre.org/data/definitions/400.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b113_request_without_timeout.html
   Location: src\ru\hse\client\ApiClient.py:68:23
67              try:
68                  response = requests.post(
69                      f"{self.connection_uri}/register", json=data, headers=headers
70                  )
71                  response.raise_for_status()

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: src\ru\hse\client\ApiClient.py:79:15
78          def ping_server(self, host: str):
79              return subprocess.Popen(f"ping -1 {host}", shell=True)
80

--------------------------------------------------
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified, security issue.
   Severity: High   Confidence: High
   CWE: CWE-78 (https://cwe.mitre.org/data/definitions/78.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b602_subprocess_popen_with_shell_equals_true.html
   Location: src\ru\hse\client\ApiClient.py:83:15
82              _ = retry_count
83              proc = subprocess.Popen(f"ping -c 1 {host}", shell=True)
84              return proc.wait() == 0

--------------------------------------------------
>> Issue: [B113:request_without_timeout] Call to requests without timeout
   Severity: Medium   Confidence: Low
   CWE: CWE-400 (https://cwe.mitre.org/data/definitions/400.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b113_request_without_timeout.html
   Location: src\ru\hse\client\ApiClient.py:91:23
90              try:
91                  response = requests.post(
92                      f"{self.connection_uri}/login", json=data, headers=headers
93                  )
94

--------------------------------------------------
>> Issue: [B113:request_without_timeout] Call to requests without timeout
   Severity: Medium   Confidence: Low
   CWE: CWE-400 (https://cwe.mitre.org/data/definitions/400.html)
   More Info: https://bandit.readthedocs.io/en/1.9.4/plugins/b113_request_without_timeout.html
   Location: src\ru\hse\client\ApiClient.py:106:23
105             try:
106                 response = requests.post(
107                     f"{self.connection_uri}/account/logout", json=json_body, headers=headers
108                 )
109

--------------------------------------------------

Code scanned:
        Total lines of code: 699
        Total lines skipped (#nosec): 0

Run metrics:
        Total issues (by severity):
                Undefined: 0
                Low: 7
                Medium: 6
                High: 3
        Total issues (by confidence):
                Undefined: 0
                Low: 6
                Medium: 1
                High: 9
Files skipped (0):
```

изменила:
- теперь генерация приватного ключа происходит при помощи специализированной библиотеки secrets. под капотом secrets.randbits обращается к криптографически стойкому генератору случайных чисел - BCryptGenRandom в моем случае, так делала на винде
- в классе OperationResponce заменила picle на json, так как злоумышленник может сформировать специальный бинарный пакет, который при вызове pickle.loads() выполнит произвольный системный код на компьютере
- изменила значение именованного аргумента в AccountManager.get_encoded_password на None
- убрала assert-ы из методов и заменила на if
- добавила timeout в 3 секунды на подключение и 10 на получение ответа в вызов requests.post в методах ApiClient
- сделала, чтобы выполнялась сертификация при вызове post в ApiClient.deposit

в итоге добилась такого вывода

```
[main]  INFO    profile include tests: None
[main]  INFO    profile exclude tests: None
[main]  INFO    cli include tests: None
[main]  INFO    cli exclude tests: None
[main]  INFO    running on Python 3.14.3
Run started:2026-12-13 05:11:19.748354+00:00

Test results:
        No issues identified.

Code scanned:
        Total lines of code: 725
        Total lines skipped (#nosec): 0

Run metrics:
        Total issues (by severity):
                Undefined: 0
                Low: 0
                Medium: 0
                High: 0
        Total issues (by confidence):
                Undefined: 0
                Low: 0
                Medium: 0
                High: 0
Files skipped (0):
```

после всего еще раз перезапустила все руками и пофиксила те, моменты которые подпортились в процессе исправления ошибок, найденных предыдущими инструментами

## GitHub Actions

в .github\workflows\static-analysis.yml создала файл с проверками. настроила триггер на push


## Дополнительная часть

тестировала с помощью команд ниже

```
bandit -r src tests -c pyrefly.toml
```

было так

```
...
Code scanned:
        Total lines of code: 2092
        Total lines skipped (#nosec): 0

Run metrics:
        Total issues (by severity):
                Undefined: 0
                Low: 40
                Medium: 0
                High: 0
        Total issues (by confidence):
                Undefined: 0
                Low: 0
                Medium: 33
                High: 7
Files skipped (0):
```

добавила в pyrefly.toml:
- игнорирование ассертов (B101) и захардкоженых строк (B105), так как без них не будут правильно работать тесты
- импорт subprocess (B404), вызов команд без shell=True (B603) и обращение к исполняемым файлам по короткому имени без полного пути (B607), так как это используется в тестах для запуска сервера и утилит
- использование стандартного генератора псевдослучайных чисел random (B311), так как он применяется для генерации тестовых данных
- подавление пустых блоков try-except-pass (B110), которые нужны при очистке ресурсов и остановке процессов в тестах

стало так:

```
...
Code scanned:
        Total lines of code: 2092
        Total lines skipped (#nosec): 0

Run metrics:
        Total issues (by severity):
                Undefined: 0
                Low: 0
                Medium: 0
                High: 0
        Total issues (by confidence):
                Undefined: 0
                Low: 0
                Medium: 0
                High: 0
Files skipped (0):
```

дальше запустила 

```
vulture tests --min-confidence 60
```

не удаляла
- return_value, так как его читает unittest.mock внутри своего исходного кода
- side_effect по той же причине

стало вот так:

```
tests\ru\hse\client\TestServerClientSystem.py:24: unused method 'server_for_tests' (60% confidence)
tests\ru\hse\client\TestServerlessAccountManagerAuth.py:24: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountManagerAuth.py:47: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountManagerAuth.py:91: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountManagerAuth.py:125: unused attribute 'side_effect' (60% confidence)
tests\ru\hse\client\TestServerlessAccountManagerAuth.py:166: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountManagerAuth.py:169: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountManagerAuth.py:196: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountManagerAuth.py:199: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountManagerAuth.py:236: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountManagerAuth.py:239: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountManagerAuth.py:427: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountManagerAuth.py:430: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountModuleData.py:42: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountModuleData.py:87: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountModuleData.py:139: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountModuleData.py:175: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountModuleData.py:176: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountModuleData.py:218: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountModuleData.py:267: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessAccountModuleData.py:310: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationAuth.py:24: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationAuth.py:55: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationAuth.py:80: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationAuth.py:83: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationAuth.py:86: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationAuth.py:110: unused attribute 'side_effect' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationAuth.py:141: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationAuth.py:144: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationAuth.py:200: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationAuth.py:203: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationAuth.py:231: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationAuth.py:234: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationAuth.py:262: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationAuth.py:265: unused attribute 'side_effect' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:24: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:27: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:51: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:54: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:57: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:99: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:102: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:138: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:141: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:165: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:168: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:171: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:197: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:200: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:203: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:238: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:241: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:244: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:247: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:250: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:290: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:293: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:328: unused attribute 'side_effect' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:332: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:333: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:336: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:367: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:370: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:403: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:406: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:409: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:436: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:439: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:442: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:445: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:471: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:474: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:477: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:510: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:513: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:516: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:519: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:522: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:561: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:564: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:602: unused attribute 'side_effect' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:606: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:609: unused attribute 'return_value' (60% confidence)
tests\ru\hse\client\TestServerlessClientIntegrationData.py:610: unused attribute 'return_value' (60% confidence)
```
