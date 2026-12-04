# BID monitor digest

- Generated: `2026-12-04T20:50:03.882015+03:00` (Europe/Moscow)
- Window: last **12** hours
- Host: VPS `/opt/test_BID_AI`
- Git HEAD: `54066b4 fix(monitor): restore Influx graphs WRITE-only and stop ENOSPC false alerts.`

## Influx volume

- `bid_failure`: 39 точек (~1д)
- `bid_lk_pytest`: 60 точек (~1д)
- `bid_lk_run`: 1152 точек (~1д)
- `bid_run`: 10 точек (~1д)

## Failures (bid_failure)

- `2026-12-04 14:22:51.139062+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-04 14:17:51.220135+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-04 14:12:49.602205+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-04 14:07:51.850804+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-04 14:02:54.900384+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-04 13:57:51.940247+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-04 07:52:22.262646+00:00` | Лендинг + мин ЛК (5 мин) | `landing_chatbot_icon` | Лендинг: иконка чат-бота | landing_chatbot_icon | landing | https://bid.gazprom-neft.ru/ | Лендинг: иконка чат-бота не отображается
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `landing_mincifry` | Лендинг: страница Минцифр (сертификаты) | landing_mincifry | landing | https://bid.gazprom-neft.ru/ | Chrome занят прогоном «health» (pid=2585849) — ждали 90 с
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `legal_documents_bulk` | Юридические документы (оферты, cookie) | landing HTTP 404: Not Found (https://bid.gazprom-neft.ru/api/gateway/global/legal-documents/v1?filtering=name%20in%20(BID_Agreement_processing_of_personal_data,BID_Agreement_processing_of_personal_dat
- `2026-12-04 14:26:00.646598+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/error/500 | HTTP 500 | ЛК вернул HTTP error page после входа, URL: https://lk.bid.gazprom-neft.ru/error/500
- `2026-12-04 14:22:51.139062+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-04 14:17:51.220135+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-04 14:12:49.602205+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-04 14:07:51.850804+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-04 14:02:54.900384+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-04 13:57:51.940247+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-04 10:01:20.409951+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/error/500 | HTTP 500 | ЛК вернул HTTP error page после входа, URL: https://lk.bid.gazprom-neft.ru/error/500
- `2026-12-04 06:41:20.629928+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/error/500 | HTTP 500 | ЛК вернул HTTP error page после входа, URL: https://lk.bid.gazprom-neft.ru/error/500
- `2026-12-04 06:37:02.064750+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/error/500 | HTTP 500 | ЛК вернул HTTP error page после входа, URL: https://lk.bid.gazprom-neft.ru/error/500
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `service_providers` | Список сервисов на главной | landing HTTP 404: Not Found (https://bid.gazprom-neft.ru/api/gateway/public/api/public/service-provider)
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_auth_login_url_is_excluded_from_success_checks` | tests/api/test_public_api.py::test_auth_login_url_is_excluded_from_success_checks | test_auth_login_url_is_excluded_from_success_checks | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_landing_api_method_returns_2xx[legal_documents_bulk]` | tests/api/test_landing_devtools_api.py::test_landing_api_method_returns_2xx[legal_documents_bulk] | test_landing_api_method_returns_2xx[legal_documents_bulk] | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_legal_document_by_name_returns_2xx[BID_Advertising_consent]` | tests/api/test_landing_devtools_api.py::test_legal_document_by_name_returns_2xx[BID_Advertising_consent] | test_legal_document_by_name_returns_2xx[BID_Advertising_consent] | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_legal_document_by_name_returns_2xx[BID_Agreement_of_using]` | tests/api/test_landing_devtools_api.py::test_legal_document_by_name_returns_2xx[BID_Agreement_of_using] | test_legal_document_by_name_returns_2xx[BID_Agreement_of_using] | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_legal_document_by_name_returns_2xx[BID_Agreement_processing_of_personal_data]` | …/api/test_landing_devtools_api.py::test_legal_document_by_name_returns_2xx[BID_Agreement_processing_of_personal_data] | test_legal_document_by_name_returns_2xx[BID_Agreement_processing_of_personal_data] | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_legal_document_by_name_returns_2xx[BID_Agreement_processing_of_personal_data_CURATOR]` | …t_landing_devtools_api.py::test_legal_document_by_name_returns_2xx[BID_Agreement_processing_of_personal_data_CURATOR] | test_legal_document_by_name_returns_2xx[BID_Agreement_processing_of_personal_data_CURATOR] | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_legal_document_by_name_returns_2xx[BID_Agreement_processing_of_personal_data_for_visitors]` | …ding_devtools_api.py::test_legal_document_by_name_returns_2xx[BID_Agreement_processing_of_personal_data_for_visitors] | test_legal_document_by_name_returns_2xx[BID_Agreement_processing_of_personal_data_for_visitors] | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_legal_document_by_name_returns_2xx[BID_Policy_processing_of_personal_data]` | tests/api/test_landing_devtools_api.py::test_legal_document_by_name_returns_2xx[BID_Policy_processing_of_personal_data] | test_legal_document_by_name_returns_2xx[BID_Policy_processing_of_personal_data] | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_legal_document_by_name_returns_2xx[BID_Services_and_partners]` | tests/api/test_landing_devtools_api.py::test_legal_document_by_name_returns_2xx[BID_Services_and_partners] | test_legal_document_by_name_returns_2xx[BID_Services_and_partners] | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_legal_document_by_name_returns_2xx[Policy_using_of_cookie]` | tests/api/test_landing_devtools_api.py::test_legal_document_by_name_returns_2xx[Policy_using_of_cookie] | test_legal_document_by_name_returns_2xx[Policy_using_of_cookie] | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_legal_documents_api_returns_json` | tests/api/test_public_api.py::test_legal_documents_api_returns_json | test_legal_documents_api_returns_json | ...
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_public_api_endpoint_returns_2xx[/api/gateway/global/legal-documents/v1?filtering=name%20in%20(BID_Agreement_processing_of_p` | …cookie,BID_Services_and_partners,BID_Agreement_processing_of_personal_data_for_visitors)%20and%20isValid%20eq%20true] | test_public_api_endpoint_returns_2xx[/api/gateway/global/legal-documents/v1?filtering=name%20in%20(BID_Agreement_processing_of_personal_data,BID_Agreement_processing_of_personal_data_CURATOR,BID_Policy_processing_of_personal_data,BID_Agreement_of_using,BID_Advertising_consent,Policy_using_of_cookie,BID_Services_and_partners,BID_Agreement_processing_of_personal_data_for_visitors)%20and%20isValid%20
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_service_provider_api_returns_json` | tests/api/test_public_api.py::test_service_provider_api_returns_json | test_service_provider_api_returns_json | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_service_provider_filter_by_tag_returns_2xx[B2B` | tests/api/test_landing_devtools_api.py::test_service_provider_filter_by_tag_returns_2xx[B2B | test_service_provider_filter_by_tag_returns_2xx[B2B | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_service_provider_filter_by_tag_returns_2xx[\u0414\u0440\u0443\u0433\u0438\u0435` | …pi/test_landing_devtools_api.py::test_service_provider_filter_by_tag_returns_2xx[\u0414\u0440\u0443\u0433\u0438\u0435 | test_service_provider_filter_by_tag_returns_2xx[\u0414\u0440\u0443\u0433\u0438\u0435 | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_service_provider_filter_by_tag_returns_2xx[\u041f\u043e\u0434\u0434\u0435\u0440\u0436\u043a\u0430` | …vtools_api.py::test_service_provider_filter_by_tag_returns_2xx[\u041f\u043e\u0434\u0434\u0435\u0440\u0436\u043a\u0430 | test_service_provider_filter_by_tag_returns_2xx[\u041f\u043e\u0434\u0434\u0435\u0440\u0436\u043a\u0430 | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_service_provider_filter_by_tag_returns_2xx[\u041f\u043e\u043a\u0443\u043f\u0430\u0442\u0435\u043b\u044f\u043c]` | …::test_service_provider_filter_by_tag_returns_2xx[\u041f\u043e\u043a\u0443\u043f\u0430\u0442\u0435\u043b\u044f\u043c] | test_service_provider_filter_by_tag_returns_2xx[\u041f\u043e\u043a\u0443\u043f\u0430\u0442\u0435\u043b\u044f\u043c] | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_service_provider_filter_by_tag_returns_2xx[\u041f\u043e\u0441\u0442\u0430\u0432\u0449\u0438\u043a\u0430\u043c]` | …::test_service_provider_filter_by_tag_returns_2xx[\u041f\u043e\u0441\u0442\u0430\u0432\u0449\u0438\u043a\u0430\u043c] | test_service_provider_filter_by_tag_returns_2xx[\u041f\u043e\u0441\u0442\u0430\u0432\u0449\u0438\u043a\u0430\u043c] | unknown error
- `2026-12-04 14:01:42.586953+00:00` | Лендинг + сервисы (2×/день) | `test_service_provider_tags_match_landing_tabs` | tests/api/test_landing_devtools_api.py::test_service_provider_tags_match_landing_tabs | test_service_provider_tags_match_landing_tabs | unknown error

## health.log (FAIL/ERROR/WARN/ImportError)

```
[FAIL] landing_chatbot_icon 31860ms Лендинг: иконка чат-бота не отображается
[FAIL] lk_auth_login 45141ms Message:
Alert suppressed: health fail streak 1/2
Metrics sent to InfluxDB (run_status=fail)
Health monitor finished in 167.3s — FAIL (run_status=fail)
[FAIL] landing_chatbot_icon 32113ms Лендинг: иконка чат-бота не отображается
[FAIL] lk_auth_login 45129ms Message:
Alert suppressed: health fail streak 3/2
Metrics sent to InfluxDB (run_status=fail)
Health monitor finished in 167.3s — FAIL (run_status=fail)
[FAIL] landing_chatbot_icon 32150ms Лендинг: иконка чат-бота не отображается
[FAIL] lk_auth_login 45031ms Message:
Alert suppressed: health fail streak 4/2
Metrics sent to InfluxDB (run_status=fail)
Health monitor finished in 166.9s — FAIL (run_status=fail)
[FAIL] landing_chatbot_icon 31741ms Лендинг: иконка чат-бота не отображается
[FAIL] lk_auth_login 45027ms Message:
Alert suppressed: health fail streak 5/2
Metrics sent to InfluxDB (run_status=fail)
Health monitor finished in 166.6s — FAIL (run_status=fail)
[lk] 4xx/5xx на попытке 1/2: ЛК вернул HTTP error page после входа, URL: https://lk.bid.gazprom-neft.ru/error/500. Повтор через 10 с (слот 5xx не greening)…
[FAIL] lk_auth_login 11606ms ЛК вернул HTTP error page после входа, URL: https://lk.bid.gazprom-neft.ru/error/500
Alert suppressed: health fail streak 7/1
Metrics sent to InfluxDB (run_status=fail)
Health monitor finished in 56.1s — FAIL (run_status=fail)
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

