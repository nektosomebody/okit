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
extend-ignore = CCR001, E203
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

после  этого создала ruff.toml и  добавила исключение : игнорировать регистр имен полей для совместимости с тестами

```
[lint]
extend-ignore = ["N999"]
```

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

все остальные замечания с меньшей долей уверенности добавлены в vulture_whitelist.py

## bandit

