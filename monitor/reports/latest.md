# BID monitor digest

- Generated: `2026-12-15T20:50:01.577650+03:00` (Europe/Moscow)
- Window: last **12** hours
- Host: VPS `/opt/test_BID_AI`
- Git HEAD: `54066b4 fix(monitor): restore Influx graphs WRITE-only and stop ENOSPC false alerts.`

## Influx volume

- `bid_failure`: 54 точек (~1д)
- `bid_lk_pytest`: 60 точек (~1д)
- `bid_lk_run`: 1152 точек (~1д)
- `bid_run`: 10 точек (~1д)

## Failures (bid_failure)

- `2026-12-15 08:08:45.660614+00:00` | Лендинг + мин ЛК (5 мин) | `health_ui` | health_ui | health_ui | landing | https://bid.gazprom-neft.ru/ | HTTPConnectionPool(host='localhost', port=39789): Max retries exceeded with url: /session/d19aa121f2f4cc5ec4a5be7fc068c1e4/frame (Caused by NewConnectionError("HTTPConnection(host='localhost', port=39
- `2026-12-15 08:03:44.265895+00:00` | Лендинг + мин ЛК (5 мин) | `health_ui` | health_ui | health_ui | landing | https://bid.gazprom-neft.ru/ | HTTPConnectionPool(host='localhost', port=48169): Max retries exceeded with url: /session/0d788e591726c682d415240e1b67bd78/frame (Caused by NewConnectionError("HTTPConnection(host='localhost', port=48
- `2026-12-15 10:28:09.801752+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-15 10:18:29.625767+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-15 10:13:17.675165+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-15 10:08:17.673511+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-15 10:03:30.713960+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-15 09:58:28.796453+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-15 09:53:52.402850+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-15 09:43:26.927931+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-15 09:18:45.984618+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-15 09:13:42.972828+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-15 08:42:29.403341+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-15 10:18:29.625767+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | ЛК не загрузился после входа (нет бейджа пользователя), URL: https://lk.bid.gazprom-neft.ru/service-providers
- `2026-12-15 10:13:17.675165+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | ЛК не загрузился после входа (нет бейджа пользователя), URL: https://lk.bid.gazprom-neft.ru/service-providers
- `2026-12-15 10:08:17.673511+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/error/500 | HTTP 500 | ЛК вернул HTTP error page после входа, URL: https://lk.bid.gazprom-neft.ru/error/500
- `2026-12-15 10:03:30.713960+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | ЛК не загрузился после входа (нет бейджа пользователя), URL: https://lk.bid.gazprom-neft.ru/service-providers
- `2026-12-15 09:58:28.796453+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | ЛК не загрузился после входа (нет бейджа пользователя), URL: https://lk.bid.gazprom-neft.ru/service-providers
- `2026-12-15 09:53:52.402850+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | ЛК не загрузился после входа (нет бейджа пользователя), URL: https://lk.bid.gazprom-neft.ru/service-providers
- `2026-12-15 09:47:21.326689+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/error/500 | HTTP 500 | ЛК вернул HTTP error page после входа, URL: https://lk.bid.gazprom-neft.ru/error/500
- `2026-12-15 09:43:26.927931+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | ЛК не загрузился после входа (нет бейджа пользователя), URL: https://lk.bid.gazprom-neft.ru/service-providers
- `2026-12-15 09:18:45.984618+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | signal 15: health превысил слот 5 мин
- `2026-12-15 09:13:42.972828+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | signal 15: health превысил слот 5 мин
- `2026-12-15 09:37:53.952019+00:00` | Боевой прогон ЛК (2 ч) | `test_auth_redirects_to_lk` | tests/lk/test_lk_auth.py::test_auth_redirects_to_lk | test_auth_redirects_to_lk | TimeoutException: element not found / wait timed out
- `2026-12-15 17:33:23.526162+00:00` | Боевой прогон ЛК (2 ч) | `test_company_in_service_provider` | tests/lk/test_lk_auth.py::test_company_in_service_provider | test_company_in_service_provider | TimeoutException: element not found / wait timed out
- `2026-12-15 15:33:23.262372+00:00` | Боевой прогон ЛК (2 ч) | `test_company_in_service_provider` | tests/lk/test_lk_auth.py::test_company_in_service_provider | test_company_in_service_provider | TimeoutException: element not found / wait timed out
- `2026-12-15 13:33:34.725241+00:00` | Боевой прогон ЛК (2 ч) | `test_company_in_service_provider` | tests/lk/test_lk_auth.py::test_company_in_service_provider | test_company_in_service_provider | TimeoutException: element not found / wait timed out
- `2026-12-15 17:33:23.526162+00:00` | Боевой прогон ЛК (2 ч) | `test_fio_in_service_provider` | tests/lk/test_lk_auth.py::test_fio_in_service_provider | test_fio_in_service_provider | TimeoutException: element not found / wait timed out
- `2026-12-15 15:33:23.262372+00:00` | Боевой прогон ЛК (2 ч) | `test_fio_in_service_provider` | tests/lk/test_lk_auth.py::test_fio_in_service_provider | test_fio_in_service_provider | TimeoutException: element not found / wait timed out
- `2026-12-15 13:33:34.725241+00:00` | Боевой прогон ЛК (2 ч) | `test_fio_in_service_provider` | tests/lk/test_lk_auth.py::test_fio_in_service_provider | test_fio_in_service_provider | TimeoutException: element not found / wait timed out
- `2026-12-15 17:33:23.526162+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_apply_button_without_submit` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_apply_button_without_submit | test_lk_accreditation_apply_button_without_submit | Failed: Раздел «Аккредитация» не загрузился или нет текущего уровня
- `2026-12-15 15:33:23.262372+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_apply_button_without_submit` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_apply_button_without_submit | test_lk_accreditation_apply_button_without_submit | Failed: Раздел «Аккредитация» не загрузился или нет текущего уровня
- `2026-12-15 13:33:34.725241+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_apply_button_without_submit` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_apply_button_without_submit | test_lk_accreditation_apply_button_without_submit | Failed: Раздел «Аккредитация» не загрузился или нет текущего уровня
- `2026-12-15 09:37:53.952019+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_apply_button_without_submit` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_apply_button_without_submit | test_lk_accreditation_apply_button_without_submit | TimeoutException: element not found / wait timed out
- `2026-12-15 17:33:23.526162+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_current_level_displayed` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_current_level_displayed | test_lk_accreditation_current_level_displayed | LkPageError: Не отображается текущий уровень аккредитации
- `2026-12-15 15:33:23.262372+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_current_level_displayed` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_current_level_displayed | test_lk_accreditation_current_level_displayed | LkPageError: Не отображается текущий уровень аккредитации
- `2026-12-15 13:33:34.725241+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_current_level_displayed` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_current_level_displayed | test_lk_accreditation_current_level_displayed | LkPageError: Не отображается текущий уровень аккредитации
- `2026-12-15 17:33:23.526162+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_level_selection_visible` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_level_selection_visible | test_lk_accreditation_level_selection_visible | Failed: Раздел «Аккредитация» не загрузился или нет текущего уровня
- `2026-12-15 15:33:23.262372+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_level_selection_visible` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_level_selection_visible | test_lk_accreditation_level_selection_visible | Failed: Раздел «Аккредитация» не загрузился или нет текущего уровня
- `2026-12-15 13:33:34.725241+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_level_selection_visible` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_level_selection_visible | test_lk_accreditation_level_selection_visible | Failed: Раздел «Аккредитация» не загрузился или нет текущего уровня
- `2026-12-15 09:37:53.952019+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_level_selection_visible` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_level_selection_visible | test_lk_accreditation_level_selection_visible | TimeoutException: element not found / wait timed out
- `2026-12-15 17:33:23.526162+00:00` | Боевой прогон ЛК (2 ч) | `test_service_provider_opens` | tests/lk/test_lk_auth.py::test_service_provider_opens | test_service_provider_opens | TimeoutException: element not found / wait timed out
- `2026-12-15 15:33:23.262372+00:00` | Боевой прогон ЛК (2 ч) | `test_service_provider_opens` | tests/lk/test_lk_auth.py::test_service_provider_opens | test_service_provider_opens | TimeoutException: element not found / wait timed out
- `2026-12-15 13:33:34.725241+00:00` | Боевой прогон ЛК (2 ч) | `test_service_provider_opens` | tests/lk/test_lk_auth.py::test_service_provider_opens | test_service_provider_opens | TimeoutException: element not found / wait timed out

## health.log (FAIL/ERROR/WARN/ImportError)

```
Health monitor finished in 136.7s — FAIL (run_status=fail)
[FAIL] landing_chatbot_icon 32388ms Лендинг: иконка чат-бота не отображается
[FAIL] lk_auth_login 61748ms ЛК не загрузился после входа (нет бейджа пользователя), URL: https://lk.bid.gazprom-neft.ru/service-providers
Alert suppressed: health fail streak 5/2
Metrics sent to InfluxDB (run_status=fail)
Health monitor finished in 209.0s — FAIL (run_status=fail)
[FAIL] landing_chatbot_icon 32880ms Лендинг: иконка чат-бота не отображается
[FAIL] lk_auth_login 63703ms ЛК не загрузился после входа (нет бейджа пользователя), URL: https://lk.bid.gazprom-neft.ru/service-providers
Alert suppressed: health fail streak 6/2
Metrics sent to InfluxDB (run_status=fail)
Health monitor finished in 204.1s — FAIL (run_status=fail)
[FAIL] landing_chatbot_icon 31877ms Лендинг: иконка чат-бота не отображается
[FAIL] lk_auth_login 45783ms ЛК вернул HTTP error page после входа, URL: https://lk.bid.gazprom-neft.ru/error/500
Alert suppressed: health fail streak 8/1
Metrics sent to InfluxDB (run_status=fail)
Health monitor finished in 193.0s — FAIL (run_status=fail)
[FAIL] landing_chatbot_icon 32688ms Лендинг: иконка чат-бота не отображается
[FAIL] lk_auth_login 62342ms ЛК не загрузился после входа (нет бейджа пользователя), URL: https://lk.bid.gazprom-neft.ru/service-providers
Alert suppressed: health fail streak 9/2
Metrics sent to InfluxDB (run_status=fail)
Health monitor finished in 193.1s — FAIL (run_status=fail)
[FAIL] landing_chatbot_icon 32467ms Лендинг: иконка чат-бота не отображается
[FAIL] lk_auth_login 65470ms ЛК не загрузился после входа (нет бейджа пользователя), URL: https://lk.bid.gazprom-neft.ru/service-providers
Alert suppressed: health fail streak 10/2
Metrics sent to InfluxDB (run_status=fail)
Health monitor finished in 204.8s — FAIL (run_status=fail)
[FAIL] landing_chatbot_icon 32315ms Лендинг: иконка чат-бота не отображается
Alert suppressed: health fail streak 1/2
Metrics sent to InfluxDB (run_status=fail)
Health monitor finished in 185.2s — FAIL (run_status=fail)
```

## lk-pytest.log (FAIL/ERROR/ImportError|failed=)

```
plugins: rerunfailures-16.5, allure-pytest-2.16.0, playwright-0.8.0, base-url-2.1.0, xdist-3.8.0
LK pytest: 10/10 passed, failed=0, errors=0, skipped=0 in 184.0s
WARN: InfluxDB write failed: (500)
Reason: Internal Server Error
HTTP response headers: HTTPHeaderDict({'Content-Type': 'application/json; charset=utf-8', 'X-Influxdb-Build': 'OSS', 'X-Influxdb-Version': 'v2.7.12', 'X-Platform-Error-Code': 'internal error', 'Date': 'Tue, 03 Nov 2026 13:23:08 GMT', 'Content-Length': '215'})
HTTP response body: {"code":"internal error","message":"unexpected error writing points to database: engine: error writing WAL entry: write /var/lib/influxdb2/engine/wal/9d50e68af0e6d497/autogen/15/_00001.wal: no space left on device"}
plugins: rerunfailures-16.5, allure-pytest-2.16.0, playwright-0.8.0, base-url-2.1.0, xdist-3.8.0
LK pytest: 10/10 passed, failed=0, errors=0, skipped=0 in 169.6s
WARN: InfluxDB write failed: (500)
Reason: Internal Server Error
HTTP response headers: HTTPHeaderDict({'Content-Type': 'application/json; charset=utf-8', 'X-Influxdb-Build': 'OSS', 'X-Influxdb-Version': 'v2.7.12', 'X-Platform-Error-Code': 'internal error', 'Date': 'Tue, 03 Nov 2026 15:22:53 GMT', 'Content-Length': '215'})
HTTP response body: {"code":"internal error","message":"unexpected error writing points to database: engine: error writing WAL entry: write /var/lib/influxdb2/engine/wal/9d50e68af0e6d497/autogen/15/_00001.wal: no space left on device"}
plugins: rerunfailures-16.5, allure-pytest-2.16.0, playwright-0.8.0, base-url-2.1.0, xdist-3.8.0
LK pytest: 10/10 passed, failed=0, errors=0, skipped=0 in 167.9s
plugins: rerunfailures-16.5, allure-pytest-2.16.0, playwright-0.8.0, base-url-2.1.0, xdist-3.8.0
LK pytest: 10/10 passed, failed=0, errors=0, skipped=0 in 169.8s
plugins: rerunfailures-16.5, allure-pytest-2.16.0, playwright-0.8.0, base-url-2.1.0, xdist-3.8.0
LK pytest: 10/10 passed, failed=0, errors=0, skipped=0 in 165.6s
plugins: rerunfailures-16.5, allure-pytest-2.16.0, playwright-0.8.0, base-url-2.1.0, xdist-3.8.0
LK pytest: 10/10 passed, failed=0, errors=0, skipped=0 in 164.2s
plugins: rerunfailures-16.5, allure-pytest-2.16.0, playwright-0.8.0, base-url-2.1.0, xdist-3.8.0
LK pytest: 10/10 passed, failed=0, errors=0, skipped=0 in 164.5s
plugins: rerunfailures-16.5, allure-pytest-2.16.0, playwright-0.8.0, base-url-2.1.0, xdist-3.8.0
LK pytest: 10/10 passed, failed=0, errors=0, skipped=0 in 172.3s
plugins: rerunfailures-16.5, allure-pytest-2.16.0, playwright-0.8.0, base-url-2.1.0, xdist-3.8.0
LK pytest: 10/10 passed, failed=0, errors=0, skipped=0 in 159.6s
plugins: rerunfailures-16.5, allure-pytest-2.16.0, playwright-0.8.0, base-url-2.1.0, xdist-3.8.0
LK pytest: 10/10 passed, failed=0, errors=0, skipped=0 in 161.0s
plugins: rerunfailures-16.5, allure-pytest-2.16.0, playwright-0.8.0, base-url-2.1.0, xdist-3.8.0
LK pytest: 10/10 passed, failed=0, errors=0, skipped=0 in 164.8s
```

## cron.log (daily) tail markers

```
=== BID Daily Monitor ===
Pytest: 39/39 passed, failed=0, errors=0 in 6.6s
WARN: InfluxDB write_pytest_run failed: (500)
Reason: Internal Server Error
HTTP response headers: HTTPHeaderDict({'Content-Type': 'application/json; charset=utf-8', 'X-Influxdb-Build': 'OSS', 'X-Influxdb-Version': 'v2.7.12', 'X-Platform-Error-Code': 'internal error', 'Date': 'Tue, 03 Nov 2026 14:01:24 GMT', 'Content-Length': '215'})
HTTP response body: {"code":"internal error","message":"unexpected error writing points to database: engine: error writing WAL entry: write /var/lib/influxdb2/engine/wal/9d50e68af0e6d497/autogen/15/_00001.wal: no space left on device"}
WARN: InfluxDB write_check_results failed: (500)
Reason: Internal Server Error
HTTP response headers: HTTPHeaderDict({'Content-Type': 'application/json; charset=utf-8', 'X-Influxdb-Build': 'OSS', 'X-Influxdb-Version': 'v2.7.12', 'X-Platform-Error-Code': 'internal error', 'Date': 'Tue, 03 Nov 2026 14:01:24 GMT', 'Content-Length': '215'})
HTTP response body: {"code":"internal error","message":"unexpected error writing points to database: engine: error writing WAL entry: write /var/lib/influxdb2/engine/wal/9d50e68af0e6d497/autogen/15/_00001.wal: no space left on device"}
=== BID Daily Monitor ===
Pytest: 39/39 passed, failed=0, errors=0 in 6.5s
Metrics sent to InfluxDB (run_status=ok)
```

## Agent instructions (read by Cursor Automation)

1. Classify each failure: **prod/network** (timeout, 5xx, DNS) vs **autotest bug** (selector, TimeoutException in UI, AssertionError, ImportError in tests).
2. If only prod/network — do **not** change code; summarize only.
3. If autotest bug — fix in repo and open a **Pull Request** to `main` (never push directly to main).
4. Keep changes minimal; do not touch secrets or monitor/.env.

