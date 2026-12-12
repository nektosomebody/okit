сначала запустила unit тесты. после этого исправила первые ошибки, чтобы код хотя бы запускался и работал

Account.py

1. import random 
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



дальше запускала проверки

```
pip install pyrefly
pyrefly init
pyrefly check
```

вот такие ошибки нашел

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

фиксила при помощи 
