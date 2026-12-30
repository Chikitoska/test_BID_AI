# BID monitor digest

- Generated: `2026-12-30T20:50:03.904739+03:00` (Europe/Moscow)
- Window: last **12** hours
- Host: VPS `/opt/test_BID_AI`
- Git HEAD: `54066b4 fix(monitor): restore Influx graphs WRITE-only and stop ENOSPC false alerts.`

## Influx volume

- `bid_failure`: 96 точек (~1д)
- `bid_lk_pytest`: 60 точек (~1д)
- `bid_lk_run`: 1152 точек (~1д)
- `bid_run`: 10 точек (~1д)

## Failures (bid_failure)

- `2026-12-30 14:01:47.401458+00:00` | Лендинг + сервисы (2×/день) | `landing_mincifry` | Лендинг: страница Минцифр (сертификаты) | landing_mincifry | landing | https://bid.gazprom-neft.ru/ | Chrome занят прогоном «health» (pid=1337275) — ждали 90 с
- `2026-12-30 17:46:17.008455+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 17:42:31.676025+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 17:16:04.822144+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 17:11:06.289124+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 17:06:04.524384+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 17:01:06.751194+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 16:56:03.982564+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 16:51:03.768379+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 16:46:02.991671+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 16:41:03.910734+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 16:36:04.809915+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 16:31:04.779287+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 16:26:04.387250+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 16:21:03.280767+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 16:16:04.812868+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 16:11:04.844698+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 16:06:04.029143+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 16:01:06.244163+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 15:56:04.204433+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 15:51:06.305011+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 15:46:04.315322+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 15:41:05.751422+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 15:36:05.258301+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 15:31:04.264165+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://lk.bid.gazprom-neft.ru/service-providers | Message:
- `2026-12-30 15:27:08.636574+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=vBm2jOmbZUo&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=vBm2jOmbZUo&client_data=eyJydSI6I
- `2026-12-30 15:17:08.487133+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=Xs1HcXlJyMo&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=Xs1HcXlJyMo&client_data=eyJydSI6I
- `2026-12-30 15:12:06.337794+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=1K4Nx7DqDuI&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=1K4Nx7DqDuI&client_data=eyJydSI6I
- `2026-12-30 15:07:07.289351+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=iLRn0K3usV0&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=iLRn0K3usV0&client_data=eyJydSI6I
- `2026-12-30 15:02:05.645827+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=QVfjtAOh8dY&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=QVfjtAOh8dY&client_data=eyJydSI6I
- `2026-12-30 14:57:10.901099+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=l2EgK8vYtdM&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=l2EgK8vYtdM&client_data=eyJydSI6I
- `2026-12-30 14:52:07.962287+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=p9wQCF2XaAI&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=p9wQCF2XaAI&client_data=eyJydSI6I
- `2026-12-30 14:47:08.135201+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=npQpLNq2pZo&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=npQpLNq2pZo&client_data=eyJydSI6I
- `2026-12-30 14:42:06.542961+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=IoppAN7JAwo&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=IoppAN7JAwo&client_data=eyJydSI6I
- `2026-12-30 14:37:04.526961+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=Soo7D1IoYVg&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=Soo7D1IoYVg&client_data=eyJydSI6I
- `2026-12-30 14:32:06.498219+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=S0514XXwC1A&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=S0514XXwC1A&client_data=eyJydSI6I
- `2026-12-30 14:27:08.698331+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=TZlGOmuNxOA&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=TZlGOmuNxOA&client_data=eyJydSI6I
- `2026-12-30 14:22:07.815917+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=O60ZWkeeN-4&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=O60ZWkeeN-4&client_data=eyJydSI6I
- `2026-12-30 14:17:10.763147+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=GINlXTHv8fs&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=GINlXTHv8fs&client_data=eyJydSI6I
- `2026-12-30 14:12:07.824297+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=Pr3U8lAO5bI&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=Pr3U8lAO5bI&client_data=eyJydSI6I
- `2026-12-30 14:07:07.119637+00:00` | Лендинг + мин ЛК (5 мин) | `lk_auth_login` | ЛК: вход (логин + 2FA) | lk_auth_login | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=vFrCoHtIPpo&client_data=eyJydSI6I | Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=vFrCoHtIPpo&client_data=eyJydSI6I
- `2026-12-30 17:41:26.883163+00:00` | Боевой прогон ЛК (2 ч) | `pytest` | Pytest: упало 5 из 5 | INTERNALERROR>     self._report_item(result) INTERNALERROR>   File "/opt/test_BID_AI/.venv/lib/python3.12/site-packages/allure_commons/logger.py", line 25, in _report_item INTERNALERROR>     with io.open(self._report_dir / filename, "w", encoding="utf8") as json_file: INTERNALERROR>          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ INTERNALERROR> FileNotFoundError: [Errno 2] 
- `2026-12-30 15:22:55.589012+00:00` | Боевой прогон ЛК (2 ч) | `test_auth_redirects_to_lk` | tests/lk/test_lk_auth.py::test_auth_redirects_to_lk | test_auth_redirects_to_lk | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=diR3Xs_WjbY&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONF
- `2026-12-30 13:22:58.353758+00:00` | Боевой прогон ЛК (2 ч) | `test_auth_redirects_to_lk` | tests/lk/test_lk_auth.py::test_auth_redirects_to_lk | test_auth_redirects_to_lk | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=9uLt8PGVzm8&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONF
- `2026-12-30 15:22:55.589012+00:00` | Боевой прогон ЛК (2 ч) | `test_company_in_service_provider` | tests/lk/test_lk_auth.py::test_company_in_service_provider | test_company_in_service_provider | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=diR3Xs_WjbY&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?executi
- `2026-12-30 13:22:58.353758+00:00` | Боевой прогон ЛК (2 ч) | `test_company_in_service_provider` | tests/lk/test_lk_auth.py::test_company_in_service_provider | test_company_in_service_provider | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=9uLt8PGVzm8&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?executi
- `2026-12-30 15:22:55.589012+00:00` | Боевой прогон ЛК (2 ч) | `test_company_name_in_lk` | tests/lk/test_lk_auth.py::test_company_name_in_lk | test_company_name_in_lk | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=diR3Xs_WjbY&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIG
- `2026-12-30 13:22:58.353758+00:00` | Боевой прогон ЛК (2 ч) | `test_company_name_in_lk` | tests/lk/test_lk_auth.py::test_company_name_in_lk | test_company_name_in_lk | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=9uLt8PGVzm8&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIG
- `2026-12-30 15:22:55.589012+00:00` | Боевой прогон ЛК (2 ч) | `test_fio_in_service_provider` | tests/lk/test_lk_auth.py::test_fio_in_service_provider | test_fio_in_service_provider | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=diR3Xs_WjbY&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=C
- `2026-12-30 13:22:58.353758+00:00` | Боевой прогон ЛК (2 ч) | `test_fio_in_service_provider` | tests/lk/test_lk_auth.py::test_fio_in_service_provider | test_fio_in_service_provider | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=9uLt8PGVzm8&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=C
- `2026-12-30 15:22:55.589012+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_apply_button_without_submit` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_apply_button_without_submit | test_lk_accreditation_apply_button_without_submit | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=diR3Xs_WjbY&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/requir
- `2026-12-30 13:22:58.353758+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_apply_button_without_submit` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_apply_button_without_submit | test_lk_accreditation_apply_button_without_submit | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=9uLt8PGVzm8&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/requir
- `2026-12-30 15:22:55.589012+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_current_level_displayed` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_current_level_displayed | test_lk_accreditation_current_level_displayed | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=diR3Xs_WjbY&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-a
- `2026-12-30 13:22:58.353758+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_current_level_displayed` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_current_level_displayed | test_lk_accreditation_current_level_displayed | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=9uLt8PGVzm8&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-a
- `2026-12-30 15:22:55.589012+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_level_selection_visible` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_level_selection_visible | test_lk_accreditation_level_selection_visible | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=diR3Xs_WjbY&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-a
- `2026-12-30 13:22:58.353758+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_level_selection_visible` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_level_selection_visible | test_lk_accreditation_level_selection_visible | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=9uLt8PGVzm8&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-a
- `2026-12-30 15:22:55.589012+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_navigation` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_navigation | test_lk_accreditation_navigation | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=diR3Xs_WjbY&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?executi
- `2026-12-30 13:22:58.353758+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_accreditation_navigation` | tests/lk/test_lk_accreditation.py::test_lk_accreditation_navigation | test_lk_accreditation_navigation | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=9uLt8PGVzm8&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?executi
- `2026-12-30 15:22:55.589012+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_chatbot_full_flow` | tests/lk/test_lk_chatbot.py::test_lk_chatbot_full_flow | test_lk_chatbot_full_flow | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=diR3Xs_WjbY&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONF
- `2026-12-30 13:22:58.353758+00:00` | Боевой прогон ЛК (2 ч) | `test_lk_chatbot_full_flow` | tests/lk/test_lk_chatbot.py::test_lk_chatbot_full_flow | test_lk_chatbot_full_flow | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=9uLt8PGVzm8&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONF
- `2026-12-30 15:22:55.589012+00:00` | Боевой прогон ЛК (2 ч) | `test_service_provider_opens` | tests/lk/test_lk_auth.py::test_service_provider_opens | test_service_provider_opens | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=diR3Xs_WjbY&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CO
- `2026-12-30 13:22:58.353758+00:00` | Боевой прогон ЛК (2 ч) | `test_service_provider_opens` | tests/lk/test_lk_auth.py::test_service_provider_opens | test_service_provider_opens | lk | https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CONFIGURE_TOTP&client_id=self-authentication&tab_id=9uLt8PGVzm8&client_data=eyJydSI6Imh0dHBzOi8vbGsuYmlkLmdhenByb20tbmVmdC5ydSIsInJ0IjoiY29kZSJ9 | LkAuthError: Нет поля OTP за 45 с (URL: https://id.bid.gazprom-neft.ru/realms/ecoportal/login-actions/required-action?execution=CO

## health.log (FAIL/ERROR/WARN/ImportError)

```
[FAIL] lk_auth_login 14528ms Message:
Alert suppressed: health failure classified as autotest (UI flake / Chrome/WebDriver) — Grafana orange; not paging as LK/PROD down
Health monitor finished in 59.7s — FAIL_AUTOTEST (run_status=autotest)
[FAIL] lk_auth_login 14524ms Message:
Alert suppressed: health failure classified as autotest (UI flake / Chrome/WebDriver) — Grafana orange; not paging as LK/PROD down
Health monitor finished in 60.2s — FAIL_AUTOTEST (run_status=autotest)
[FAIL] lk_auth_login 14603ms Message:
Alert suppressed: health failure classified as autotest (UI flake / Chrome/WebDriver) — Grafana orange; not paging as LK/PROD down
Health monitor finished in 60.2s — FAIL_AUTOTEST (run_status=autotest)
[FAIL] lk_auth_login 14448ms Message:
Alert suppressed: health failure classified as autotest (UI flake / Chrome/WebDriver) — Grafana orange; not paging as LK/PROD down
Health monitor finished in 58.4s — FAIL_AUTOTEST (run_status=autotest)
[FAIL] lk_auth_login 14552ms Message:
Alert suppressed: health failure classified as autotest (UI flake / Chrome/WebDriver) — Grafana orange; not paging as LK/PROD down
Health monitor finished in 59.2s — FAIL_AUTOTEST (run_status=autotest)
[FAIL] lk_auth_login 14580ms Message:
Alert suppressed: health failure classified as autotest (UI flake / Chrome/WebDriver) — Grafana orange; not paging as LK/PROD down
Health monitor finished in 59.4s — FAIL_AUTOTEST (run_status=autotest)
[FAIL] lk_auth_login 14309ms Message:
Alert suppressed: health failure classified as autotest (UI flake / Chrome/WebDriver) — Grafana orange; not paging as LK/PROD down
Health monitor finished in 59.9s — FAIL_AUTOTEST (run_status=autotest)
[FAIL] lk_auth_login 14575ms Message:
Alert suppressed: health failure classified as autotest (UI flake / Chrome/WebDriver) — Grafana orange; not paging as LK/PROD down
Health monitor finished in 61.6s — FAIL_AUTOTEST (run_status=autotest)
[FAIL] lk_auth_login 14579ms Message:
Alert suppressed: health failure classified as autotest (UI flake / Chrome/WebDriver) — Grafana orange; not paging as LK/PROD down
Health monitor finished in 60.2s — FAIL_AUTOTEST (run_status=autotest)
[FAIL] lk_auth_login 14763ms Message:
Alert suppressed: health failure classified as autotest (UI flake / Chrome/WebDriver) — Grafana orange; not paging as LK/PROD down
Health monitor finished in 62.3s — FAIL_AUTOTEST (run_status=autotest)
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

