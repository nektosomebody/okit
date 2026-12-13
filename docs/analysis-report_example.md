# 📊 Отчёт статического анализа и тестирования

## 1. Black (Проверка форматирования)
```text
All done! ✨ 🍰 ✨
16 files would be left unchanged.
✅ Passed
```
**Статус:** ✅ Успешно

## 2. Flake8 (Стиль и базовые ошибки)
```text
✅ Passed
```
**Статус:** ✅ Успешно

## 3. Flake8 Cognitive Complexity (Порог <= 7)
```text
✅ Passed
```
**Статус:** ✅ Успешно

## 4. Pyrefly (Статический анализ типов)
```text
 INFO Checking project configured at `/home/runner/work/okit/okit/pyrefly.toml`
 WARN /home/runner/work/okit/okit/pyrefly.toml: Extra keys found in config: tool
 INFO 0 errors
✅ Passed
```
**Статус:** ✅ Успешно

## 5. Vulture (Поиск мёртвого кода в src)
```text
✅ Passed
```
**Статус:** ✅ Успешно

## 6. Bandit (Сканер уязвимостей)
```text
[main]	INFO	profile include tests: None
[main]	INFO	profile exclude tests: None
[main]	INFO	cli include tests: None
[main]	INFO	cli exclude tests: None
[main]	INFO	running on Python 3.11.18
Run started:2026-12-13 07:59:46.978206+00:00

Test results:
	No issues identified.

Code scanned:
	Total lines of code: 727
	Total lines skipped (#nosec): 0
	Total potential issues skipped due to specifically being disabled (e.g., #nosec BXXX): 0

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
✅ Passed
```
**Статус:** ✅ Успешно

## 7. Unit-тесты (Pytest)
```text
.......................................................................  [100%]
71 passed in 6.42s
✅ Passed
```
**Статус:** ✅ Успешно

## 📝 Документированные исключения, настройки и разбор результатов
Дополнительные исключения не применялись.

