Last updated: 2026-12-07

# مكتبة schwab_py للغة APL

مكتبة schwab للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `schwab`.

## التثبيت

```
عمار مكتبة تحميل schwab_py
```

أو من داخل مشروعك:

```apl
استورد schwab
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `schwab`، فلازم تكون متسطبة:

```
pip install schwab-py
```

## الكلمات اللي بتضيفها

**235 عنصراً عربياً** (الدوال: 234، الثوابت: 1).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ستشواب_V_2_ديبريكاتيون_وارنينج` | `schwab.V2DeprecationWarning` | دالة |
| `ستشواب_اوث_اوث_كونتيكست` | `schwab.auth.AuthContext` | دالة |
| `ستشواب_اوث_توكين_ميتاداتا` | `schwab.auth.TokenMetadata` | دالة |
| `ستشواب_اوث_توكين_ميتاداتا_توكين_اج` | `schwab.auth.TokenMetadata.token_age` | دالة |
| `ستشواب_اوث_توكين_ميتاداتا_فروم_لوديد_توكين` | `schwab.auth.TokenMetadata.from_loaded_token` | دالة |
| `ستشواب_اوث_توكين_ميتاداتا_وراب_توكين_ين_ميتاداتا` | `schwab.auth.TokenMetadata.wrap_token_in_metadata` | دالة |
| `ستشواب_اوث_توكين_ميتاداتا_ورابيد_توكين_اكتب_فونك` | `schwab.auth.TokenMetadata.wrapped_token_write_func` | دالة |
| `ستشواب_اوث_جلب_اوث_كونتيكست` | `schwab.auth.get_auth_context` | دالة |
| `ستشواب_اوث_جلب_لوجير` | `schwab.auth.get_logger` | دالة |
| `ستشواب_اوث_ريديريكت_سيرفير_يكسيتيد_خطأ` | `schwab.auth.RedirectServerExitedError` | دالة |
| `ستشواب_اوث_ريديريكت_مهلة_خطأ` | `schwab.auth.RedirectTimeoutError` | دالة |
| `ستشواب_اوث_كلينت_فروم_اكسيس_فونكتيونس` | `schwab.auth.client_from_access_functions` | دالة |
| `ستشواب_اوث_كلينت_فروم_توكين_ملف` | `schwab.auth.client_from_token_file` | دالة |
| `ستشواب_اوث_كلينت_فروم_ريسيفيد_ورل` | `schwab.auth.client_from_received_url` | دالة |
| `ستشواب_اوث_كلينت_فروم_لوجين_فلو` | `schwab.auth.client_from_login_flow` | دالة |
| `ستشواب_اوث_كلينت_فروم_مانوال_فلو` | `schwab.auth.client_from_manual_flow` | دالة |
| `ستشواب_اوث_يسي_كلينت` | `schwab.auth.easy_client` | دالة |
| `ستشواب_ديبوج_جلب_لوجير` | `schwab.debug.get_logger` | دالة |
| `ستشواب_ديبوج_ريجيستير_ريداكتيونس` | `schwab.debug.register_redactions` | دالة |
| `ستشواب_ديبوج_ريجيستير_ريداكتيونس_فروم_ريسبونس` | `schwab.debug.register_redactions_from_response` | دالة |
| `ستشواب_ديبوج_سجل_ريداكتور` | `schwab.debug.LogRedactor` | دالة |
| `ستشواب_ديبوج_سجل_ريداكتور_ريجيستير` | `schwab.debug.LogRedactor.register` | دالة |
| `ستشواب_ديبوج_سجل_ريداكتور_ريداكت` | `schwab.debug.LogRedactor.redact` | دالة |
| `ستشواب_ديبوج_ينابل_بوج_ريبورت_تسجيل` | `schwab.debug.enable_bug_report_logging` | دالة |
| `ستشواب_ستريمينج_تدفق_جسون_ديكودير` | `schwab.streaming.StreamJsonDecoder` | دالة |
| `ستشواب_ستريمينج_تدفق_جسون_ديكودير_ديكود_جسون_نص` | `schwab.streaming.StreamJsonDecoder.decode_json_string` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت` | `schwab.streaming.StreamClient` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_أضف_اكاونت_اكتيفيتي_هاندلير` | `schwab.streaming.StreamClient.add_account_activity_handler` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_أضف_تشارت_فوتوريس_هاندلير` | `schwab.streaming.StreamClient.add_chart_futures_handler` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_أضف_تشارت_يكويتي_هاندلير` | `schwab.streaming.StreamClient.add_chart_equity_handler` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_أضف_خيارات_بوك_هاندلير` | `schwab.streaming.StreamClient.add_options_book_handler` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_أضف_سكرينير_خيار_هاندلير` | `schwab.streaming.StreamClient.add_screener_option_handler` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_أضف_سكرينير_يكويتي_هاندلير` | `schwab.streaming.StreamClient.add_screener_equity_handler` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_أضف_ليفيل_واحد_خيار_هاندلير` | `schwab.streaming.StreamClient.add_level_one_option_handler` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_أضف_ليفيل_واحد_فوتوريس_خيارات_هاندلير` | `schwab.streaming.StreamClient.add_level_one_futures_options_handler` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_أضف_ليفيل_واحد_فوتوريس_هاندلير` | `schwab.streaming.StreamClient.add_level_one_futures_handler` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_أضف_ليفيل_واحد_فوريكس_هاندلير` | `schwab.streaming.StreamClient.add_level_one_forex_handler` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_أضف_ليفيل_واحد_يكويتي_هاندلير` | `schwab.streaming.StreamClient.add_level_one_equity_handler` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_أضف_ناسداق_بوك_هاندلير` | `schwab.streaming.StreamClient.add_nasdaq_book_handler` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_أضف_نيس_بوك_هاندلير` | `schwab.streaming.StreamClient.add_nyse_book_handler` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_اكاونت_اكتيفيتي_سوب` | `schwab.streaming.StreamClient.account_activity_sub` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_اكاونت_اكتيفيتي_ونسوبس` | `schwab.streaming.StreamClient.account_activity_unsubs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_تشارت_فوتوريس_أضف` | `schwab.streaming.StreamClient.chart_futures_add` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_تشارت_فوتوريس_سوبس` | `schwab.streaming.StreamClient.chart_futures_subs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_تشارت_فوتوريس_ونسوبس` | `schwab.streaming.StreamClient.chart_futures_unsubs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_تشارت_يكويتي_أضف` | `schwab.streaming.StreamClient.chart_equity_add` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_تشارت_يكويتي_سوبس` | `schwab.streaming.StreamClient.chart_equity_subs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_تشارت_يكويتي_ونسوبس` | `schwab.streaming.StreamClient.chart_equity_unsubs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_خيارات_بوك_أضف` | `schwab.streaming.StreamClient.options_book_add` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_خيارات_بوك_سوبس` | `schwab.streaming.StreamClient.options_book_subs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_خيارات_بوك_ونسوبس` | `schwab.streaming.StreamClient.options_book_unsubs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ريق_نوم` | `schwab.streaming.StreamClient.req_num` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_سكرينير_خيار_أضف` | `schwab.streaming.StreamClient.screener_option_add` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_سكرينير_خيار_سوبس` | `schwab.streaming.StreamClient.screener_option_subs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_سكرينير_خيار_ونسوبس` | `schwab.streaming.StreamClient.screener_option_unsubs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_سكرينير_يكويتي_أضف` | `schwab.streaming.StreamClient.screener_equity_add` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_سكرينير_يكويتي_سوبس` | `schwab.streaming.StreamClient.screener_equity_subs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_سكرينير_يكويتي_ونسوبس` | `schwab.streaming.StreamClient.screener_equity_unsubs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ضبط_جسون_ديكودير` | `schwab.streaming.StreamClient.set_json_decoder` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_لوجاوت` | `schwab.streaming.StreamClient.logout` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_لوجين` | `schwab.streaming.StreamClient.login` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ليفيل_واحد_خيار_أضف` | `schwab.streaming.StreamClient.level_one_option_add` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ليفيل_واحد_خيار_سوبس` | `schwab.streaming.StreamClient.level_one_option_subs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ليفيل_واحد_خيار_ونسوبس` | `schwab.streaming.StreamClient.level_one_option_unsubs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ليفيل_واحد_فوتوريس_أضف` | `schwab.streaming.StreamClient.level_one_futures_add` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ليفيل_واحد_فوتوريس_خيارات_أضف` | `schwab.streaming.StreamClient.level_one_futures_options_add` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ليفيل_واحد_فوتوريس_خيارات_سوبس` | `schwab.streaming.StreamClient.level_one_futures_options_subs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ليفيل_واحد_فوتوريس_خيارات_ونسوبس` | `schwab.streaming.StreamClient.level_one_futures_options_unsubs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ليفيل_واحد_فوتوريس_سوبس` | `schwab.streaming.StreamClient.level_one_futures_subs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ليفيل_واحد_فوتوريس_ونسوبس` | `schwab.streaming.StreamClient.level_one_futures_unsubs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ليفيل_واحد_فوريكس_أضف` | `schwab.streaming.StreamClient.level_one_forex_add` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ليفيل_واحد_فوريكس_سوبس` | `schwab.streaming.StreamClient.level_one_forex_subs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ليفيل_واحد_فوريكس_ونسوبس` | `schwab.streaming.StreamClient.level_one_forex_unsubs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ليفيل_واحد_يكويتي_أضف` | `schwab.streaming.StreamClient.level_one_equity_add` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ليفيل_واحد_يكويتي_سوبس` | `schwab.streaming.StreamClient.level_one_equity_subs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ليفيل_واحد_يكويتي_ونسوبس` | `schwab.streaming.StreamClient.level_one_equity_unsubs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ناسداق_بوك_أضف` | `schwab.streaming.StreamClient.nasdaq_book_add` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ناسداق_بوك_سوبس` | `schwab.streaming.StreamClient.nasdaq_book_subs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_ناسداق_بوك_ونسوبس` | `schwab.streaming.StreamClient.nasdaq_book_unsubs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_نيس_بوك_أضف` | `schwab.streaming.StreamClient.nyse_book_add` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_نيس_بوك_سوبس` | `schwab.streaming.StreamClient.nyse_book_subs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_نيس_بوك_ونسوبس` | `schwab.streaming.StreamClient.nyse_book_unsubs` | دالة |
| `ستشواب_ستريمينج_تدفق_كلينت_هاندل_ميساج` | `schwab.streaming.StreamClient.handle_message` | دالة |
| `ستشواب_ستريمينج_جلب_لوجير` | `schwab.streaming.get_logger` | دالة |
| `ستشواب_ستريمينج_نيف_جسون_تدفق_ديكودير` | `schwab.streaming.NaiveJsonStreamDecoder` | دالة |
| `ستشواب_ستريمينج_نيف_جسون_تدفق_ديكودير_ديكود_جسون_نص` | `schwab.streaming.NaiveJsonStreamDecoder.decode_json_string` | دالة |
| `ستشواب_ستريمينج_ونبارسابل_ميساج` | `schwab.streaming.UnparsableMessage` | دالة |
| `ستشواب_ستريمينج_ونيكسبيكتيد_ريسبونس` | `schwab.streaming.UnexpectedResponse` | دالة |
| `ستشواب_ستريمينج_ونيكسبيكتيد_ريسبونس_كود` | `schwab.streaming.UnexpectedResponseCode` | دالة |
| `ستشواب_سكريبتس_جينيرات_توكين_فيتش_توكين` | `schwab.scripts.generate_token.fetch_token` | دالة |
| `ستشواب_سكريبتس_جينيرات_توكين_مين` | `schwab.scripts.generate_token.main` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت` | `schwab.client.base.BaseClient` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_بريفيو_وردير` | `schwab.client.base.BaseClient.preview_order` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_بلاك_وردير` | `schwab.client.base.BaseClient.place_order` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_توكين_اج` | `schwab.client.base.BaseClient.token_age` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_اكاونت` | `schwab.client.base.BaseClient.get_account` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_اكاونت_أرقام` | `schwab.client.base.BaseClient.get_account_numbers` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_اكاونتس` | `schwab.client.base.BaseClient.get_accounts` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_بريك_هيستوري` | `schwab.client.base.BaseClient.get_price_history` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_بريك_هيستوري_يفيري_أسبوع` | `schwab.client.base.BaseClient.get_price_history_every_week` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_بريك_هيستوري_يفيري_تين_دقائق` | `schwab.client.base.BaseClient.get_price_history_every_ten_minutes` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_بريك_هيستوري_يفيري_ثيرتي_دقائق` | `schwab.client.base.BaseClient.get_price_history_every_thirty_minutes` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_بريك_هيستوري_يفيري_دقيقة` | `schwab.client.base.BaseClient.get_price_history_every_minute` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_بريك_هيستوري_يفيري_فيف_دقائق` | `schwab.client.base.BaseClient.get_price_history_every_five_minutes` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_بريك_هيستوري_يفيري_فيفتين_دقائق` | `schwab.client.base.BaseClient.get_price_history_every_fifteen_minutes` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_بريك_هيستوري_يفيري_يوم` | `schwab.client.base.BaseClient.get_price_history_every_day` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_ترانساكتيون` | `schwab.client.base.BaseClient.get_transaction` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_ترانساكتيونس` | `schwab.client.base.BaseClient.get_transactions` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_خيار_سلسلة` | `schwab.client.base.BaseClient.get_option_chain` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_خيار_يكسبيراتيون_سلسلة` | `schwab.client.base.BaseClient.get_option_expiration_chain` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_كوت` | `schwab.client.base.BaseClient.get_quote` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_كوتيس` | `schwab.client.base.BaseClient.get_quotes` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_ماركيت_ساعات` | `schwab.client.base.BaseClient.get_market_hours` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_موفيرس` | `schwab.client.base.BaseClient.get_movers` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_وردير` | `schwab.client.base.BaseClient.get_order` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_ورديرس_فور_اكاونت` | `schwab.client.base.BaseClient.get_orders_for_account` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_ورديرس_فور_كل_لينكيد_اكاونتس` | `schwab.client.base.BaseClient.get_orders_for_all_linked_accounts` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_وسير_بريفيرينسيس` | `schwab.client.base.BaseClient.get_user_preferences` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_ينسترومينت_حسب_كوسيب` | `schwab.client.base.BaseClient.get_instrument_by_cusip` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_جلب_ينسترومينتس` | `schwab.client.base.BaseClient.get_instruments` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_ريبلاك_وردير` | `schwab.client.base.BaseClient.replace_order` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_ضبط_مهلة` | `schwab.client.base.BaseClient.set_timeout` | دالة |
| `ستشواب_كلينت_أساس_أساس_كلينت_كانسيل_وردير` | `schwab.client.base.BaseClient.cancel_order` | دالة |
| `ستشواب_كلينت_أساس_جلب_لوجير` | `schwab.client.base.get_logger` | دالة |
| `ستشواب_كلينت_اسينتشروناوس_اسينك_كلينت` | `schwab.client.asynchronous.AsyncClient` | دالة |
| `ستشواب_كلينت_اسينتشروناوس_اسينك_كلينت_أغلق_اسينك_سيسيون` | `schwab.client.asynchronous.AsyncClient.close_async_session` | دالة |
| `ستشواب_كلينت_اسينتشروناوس_ريجيستير_ريداكتيونس_فروم_ريسبونس` | `schwab.client.asynchronous.register_redactions_from_response` | دالة |
| `ستشواب_كلينت_سينتشروناوس_ريجيستير_ريداكتيونس_فروم_ريسبونس` | `schwab.client.synchronous.register_redactions_from_response` | دالة |
| `ستشواب_كلينت_سينتشروناوس_كلينت` | `schwab.client.synchronous.Client` | دالة |
| `ستشواب_كونتريب_وتيل_هيوريستيك_جسون_ديكودير` | `schwab.contrib.util.HeuristicJsonDecoder` | دالة |
| `ستشواب_كونتريب_وتيل_هيوريستيك_جسون_ديكودير_ديكود_جسون_نص` | `schwab.contrib.util.HeuristicJsonDecoder.decode_json_string` | دالة |
| `ستشواب_وتيلس_اكاونت_هاش_ميسماتش_استثناء` | `schwab.utils.AccountHashMismatchException` | دالة |
| `ستشواب_وتيلس_كسول_سجل` | `schwab.utils.LazyLog` | دالة |
| `ستشواب_وتيلس_كلاس_فولنام` | `schwab.utils.class_fullname` | دالة |
| `ستشواب_وتيلس_وتيلس` | `schwab.utils.Utils` | دالة |
| `ستشواب_وتيلس_وتيلس_ضبط_اكاونت_هاش` | `schwab.utils.Utils.set_account_hash` | دالة |
| `ستشواب_وتيلس_وتيلس_يكستراكت_وردير_يد` | `schwab.utils.Utils.extract_order_id` | دالة |
| `ستشواب_وتيلس_ونسوكسيسفول_وردير_استثناء` | `schwab.utils.UnsuccessfulOrderException` | دالة |
| `ستشواب_وتيلس_ينوم_ينفورسير` | `schwab.utils.EnumEnforcer` | دالة |
| `ستشواب_وتيلس_ينوم_ينفورسير_ضبط_ينفورك_ينومس` | `schwab.utils.EnumEnforcer.set_enforce_enums` | دالة |
| `ستشواب_وتيلس_ينوم_ينفورسير_كونفيرت_ينوم` | `schwab.utils.EnumEnforcer.convert_enum` | دالة |
| `ستشواب_وتيلس_ينوم_ينفورسير_كونفيرت_ينوم_يتيرابل` | `schwab.utils.EnumEnforcer.convert_enum_iterable` | دالة |
| `ستشواب_وتيلس_ينوم_ينفورسير_نوع_خطأ` | `schwab.utils.EnumEnforcer.type_error` | دالة |
| `ستشواب_ورديرس_جينيريك_ترونكات_عشري` | `schwab.orders.generic.truncate_float` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير` | `schwab.orders.generic.OrderBuilder` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_أضف_تشيلد_وردير_ستراتيجي` | `schwab.orders.generic.OrderBuilder.add_child_order_strategy` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_أضف_خيار_ليج` | `schwab.orders.generic.OrderBuilder.add_option_leg` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_أضف_يكويتي_ليج` | `schwab.orders.generic.OrderBuilder.add_equity_leg` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_إيقاف_بريك` | `schwab.orders.generic.OrderBuilder.clear_stop_price` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_إيقاف_بريك_لينك_باسيس` | `schwab.orders.generic.OrderBuilder.clear_stop_price_link_basis` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_إيقاف_بريك_لينك_نوع` | `schwab.orders.generic.OrderBuilder.clear_stop_price_link_type` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_إيقاف_بريك_وفسيت` | `schwab.orders.generic.OrderBuilder.clear_stop_price_offset` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_إيقاف_نوع` | `schwab.orders.generic.OrderBuilder.clear_stop_type` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_اكتيفاتيون_بريك` | `schwab.orders.generic.OrderBuilder.clear_activation_price` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_بريك` | `schwab.orders.generic.OrderBuilder.clear_price` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_بريك_لينك_باسيس` | `schwab.orders.generic.OrderBuilder.clear_price_link_basis` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_بريك_لينك_نوع` | `schwab.orders.generic.OrderBuilder.clear_price_link_type` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_تشيلد_وردير_ستراتيجيس` | `schwab.orders.generic.OrderBuilder.clear_child_order_strategies` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_دوراتيون` | `schwab.orders.generic.OrderBuilder.clear_duration` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_ديستيناتيون_لينك_اسم` | `schwab.orders.generic.OrderBuilder.clear_destination_link_name` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_سبيسيال_ينستروكتيون` | `schwab.orders.generic.OrderBuilder.clear_special_instruction` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_سيسيون` | `schwab.orders.generic.OrderBuilder.clear_session` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_كوانتيتي` | `schwab.orders.generic.OrderBuilder.clear_quantity` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_كومبليكس_وردير_ستراتيجي_نوع` | `schwab.orders.generic.OrderBuilder.clear_complex_order_strategy_type` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_وردير_ستراتيجي_نوع` | `schwab.orders.generic.OrderBuilder.clear_order_strategy_type` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_وردير_ليجس` | `schwab.orders.generic.OrderBuilder.clear_order_legs` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_امسح_وردير_نوع` | `schwab.orders.generic.OrderBuilder.clear_order_type` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_انسخ_إيقاف_بريك` | `schwab.orders.generic.OrderBuilder.copy_stop_price` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_انسخ_بريك` | `schwab.orders.generic.OrderBuilder.copy_price` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_بويلد` | `schwab.orders.generic.OrderBuilder.build` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_إيقاف_بريك` | `schwab.orders.generic.OrderBuilder.set_stop_price` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_إيقاف_بريك_لينك_باسيس` | `schwab.orders.generic.OrderBuilder.set_stop_price_link_basis` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_إيقاف_بريك_لينك_نوع` | `schwab.orders.generic.OrderBuilder.set_stop_price_link_type` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_إيقاف_بريك_وفسيت` | `schwab.orders.generic.OrderBuilder.set_stop_price_offset` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_إيقاف_نوع` | `schwab.orders.generic.OrderBuilder.set_stop_type` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_اكتيفاتيون_بريك` | `schwab.orders.generic.OrderBuilder.set_activation_price` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_بريك` | `schwab.orders.generic.OrderBuilder.set_price` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_بريك_لينك_باسيس` | `schwab.orders.generic.OrderBuilder.set_price_link_basis` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_بريك_لينك_نوع` | `schwab.orders.generic.OrderBuilder.set_price_link_type` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_دوراتيون` | `schwab.orders.generic.OrderBuilder.set_duration` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_ديستيناتيون_لينك_اسم` | `schwab.orders.generic.OrderBuilder.set_destination_link_name` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_سبيسيال_ينستروكتيون` | `schwab.orders.generic.OrderBuilder.set_special_instruction` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_سيسيون` | `schwab.orders.generic.OrderBuilder.set_session` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_كوانتيتي` | `schwab.orders.generic.OrderBuilder.set_quantity` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_كومبليكس_وردير_ستراتيجي_نوع` | `schwab.orders.generic.OrderBuilder.set_complex_order_strategy_type` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_وردير_ستراتيجي_نوع` | `schwab.orders.generic.OrderBuilder.set_order_strategy_type` | دالة |
| `ستشواب_ورديرس_جينيريك_وردير_بويلدير_ضبط_وردير_نوع` | `schwab.orders.generic.OrderBuilder.set_order_type` | دالة |
| `ستشواب_ورديرس_خيارات_بول_استدعاء_فيرتيكال_أغلق` | `schwab.orders.options.bull_call_vertical_close` | دالة |
| `ستشواب_ورديرس_خيارات_بول_استدعاء_فيرتيكال_افتح` | `schwab.orders.options.bull_call_vertical_open` | دالة |
| `ستشواب_ورديرس_خيارات_بول_بوت_فيرتيكال_أغلق` | `schwab.orders.options.bull_put_vertical_close` | دالة |
| `ستشواب_ورديرس_خيارات_بول_بوت_فيرتيكال_افتح` | `schwab.orders.options.bull_put_vertical_open` | دالة |
| `ستشواب_ورديرس_خيارات_بير_استدعاء_فيرتيكال_أغلق` | `schwab.orders.options.bear_call_vertical_close` | دالة |
| `ستشواب_ورديرس_خيارات_بير_استدعاء_فيرتيكال_افتح` | `schwab.orders.options.bear_call_vertical_open` | دالة |
| `ستشواب_ورديرس_خيارات_بير_بوت_فيرتيكال_أغلق` | `schwab.orders.options.bear_put_vertical_close` | دالة |
| `ستشواب_ورديرس_خيارات_بير_بوت_فيرتيكال_افتح` | `schwab.orders.options.bear_put_vertical_open` | دالة |
| `ستشواب_ورديرس_خيارات_خيار_بوي_إلى_أغلق_حد` | `schwab.orders.options.option_buy_to_close_limit` | دالة |
| `ستشواب_ورديرس_خيارات_خيار_بوي_إلى_أغلق_ماركيت` | `schwab.orders.options.option_buy_to_close_market` | دالة |
| `ستشواب_ورديرس_خيارات_خيار_بوي_إلى_افتح_حد` | `schwab.orders.options.option_buy_to_open_limit` | دالة |
| `ستشواب_ورديرس_خيارات_خيار_بوي_إلى_افتح_ماركيت` | `schwab.orders.options.option_buy_to_open_market` | دالة |
| `ستشواب_ورديرس_خيارات_خيار_سيل_إلى_أغلق_حد` | `schwab.orders.options.option_sell_to_close_limit` | دالة |
| `ستشواب_ورديرس_خيارات_خيار_سيل_إلى_أغلق_ماركيت` | `schwab.orders.options.option_sell_to_close_market` | دالة |
| `ستشواب_ورديرس_خيارات_خيار_سيل_إلى_افتح_حد` | `schwab.orders.options.option_sell_to_open_limit` | دالة |
| `ستشواب_ورديرس_خيارات_خيار_سيل_إلى_افتح_ماركيت` | `schwab.orders.options.option_sell_to_open_market` | دالة |
| `ستشواب_ورديرس_خيارات_خيار_سيمبول` | `schwab.orders.options.OptionSymbol` | دالة |
| `ستشواب_ورديرس_خيارات_خيار_سيمبول_بارس_سيمبول` | `schwab.orders.options.OptionSymbol.parse_symbol` | دالة |
| `ستشواب_ورديرس_خيارات_خيار_سيمبول_بويلد` | `schwab.orders.options.OptionSymbol.build` | دالة |
| `ستشواب_ورديرس_كومون_أول_تريجيرس_ثانية` | `schwab.orders.common.first_triggers_second` | دالة |
| `ستشواب_ورديرس_كومون_إيقاف_بريك_لينك_باسيس` | `schwab.orders.common.StopPriceLinkBasis` | دالة |
| `ستشواب_ورديرس_كومون_إيقاف_بريك_لينك_نوع` | `schwab.orders.common.StopPriceLinkType` | دالة |
| `ستشواب_ورديرس_كومون_إيقاف_نوع` | `schwab.orders.common.StopType` | دالة |
| `ستشواب_ورديرس_كومون_بريك_لينك_باسيس` | `schwab.orders.common.PriceLinkBasis` | دالة |
| `ستشواب_ورديرس_كومون_بريك_لينك_نوع` | `schwab.orders.common.PriceLinkType` | دالة |
| `ستشواب_ورديرس_كومون_تاكس_لوت_ميثود` | `schwab.orders.common.TaxLotMethod` | دالة |
| `ستشواب_ورديرس_كومون_خيار_ينستروكتيون` | `schwab.orders.common.OptionInstruction` | دالة |
| `ستشواب_ورديرس_كومون_خيار_ينسترومينت` | `schwab.orders.common.OptionInstrument` | دالة |
| `ستشواب_ورديرس_كومون_دوراتيون` | `schwab.orders.common.Duration` | دالة |
| `ستشواب_ورديرس_كومون_ديستيناتيون` | `schwab.orders.common.Destination` | دالة |
| `ستشواب_ورديرس_كومون_سبيسيال_ينستروكتيون` | `schwab.orders.common.SpecialInstruction` | دالة |
| `ستشواب_ورديرس_كومون_سيسيون` | `schwab.orders.common.Session` | دالة |
| `ستشواب_ورديرس_كومون_كومبليكس_وردير_ستراتيجي_نوع` | `schwab.orders.common.ComplexOrderStrategyType` | دالة |
| `ستشواب_ورديرس_كومون_واحد_كانسيلس_وثير` | `schwab.orders.common.one_cancels_other` | دالة |
| `ستشواب_ورديرس_كومون_وردير_ستراتيجي_نوع` | `schwab.orders.common.OrderStrategyType` | دالة |
| `ستشواب_ورديرس_كومون_وردير_نوع` | `schwab.orders.common.OrderType` | دالة |
| `ستشواب_ورديرس_كومون_يكويتي_ينستروكتيون` | `schwab.orders.common.EquityInstruction` | دالة |
| `ستشواب_ورديرس_كومون_يكويتي_ينسترومينت` | `schwab.orders.common.EquityInstrument` | دالة |
| `ستشواب_ورديرس_كومون_ينفاليد_وردير_استثناء` | `schwab.orders.common.InvalidOrderException` | دالة |
| `ستشواب_ورديرس_يكويتيس_يكويتي_بوي_إلى_كوفير_حد` | `schwab.orders.equities.equity_buy_to_cover_limit` | دالة |
| `ستشواب_ورديرس_يكويتيس_يكويتي_بوي_إلى_كوفير_ماركيت` | `schwab.orders.equities.equity_buy_to_cover_market` | دالة |
| `ستشواب_ورديرس_يكويتيس_يكويتي_بوي_حد` | `schwab.orders.equities.equity_buy_limit` | دالة |
| `ستشواب_ورديرس_يكويتيس_يكويتي_بوي_ماركيت` | `schwab.orders.equities.equity_buy_market` | دالة |
| `ستشواب_ورديرس_يكويتيس_يكويتي_سيل_حد` | `schwab.orders.equities.equity_sell_limit` | دالة |
| `ستشواب_ورديرس_يكويتيس_يكويتي_سيل_شورت_حد` | `schwab.orders.equities.equity_sell_short_limit` | دالة |
| `ستشواب_ورديرس_يكويتيس_يكويتي_سيل_شورت_ماركيت` | `schwab.orders.equities.equity_sell_short_market` | دالة |
| `ستشواب_ورديرس_يكويتيس_يكويتي_سيل_ماركيت` | `schwab.orders.equities.equity_sell_market` | دالة |
| `ستشواب_اوث_TOKEN_يندبوينت` | `schwab.auth.TOKEN_ENDPOINT` | ثابت |
