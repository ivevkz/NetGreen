# NetGreen Browser Traffic Privacy Policy

15 December 2026 · ivevkz

NetGreen Browser Traffic measures website traffic for the NetGreen desktop application. The extension starts measuring after you select **Start measuring** and grant website access in your browser. You can pause it at any time from the extension menu.

## Information processed

The extension creates per-day records with the site domain, request host, browser type, request count, and received and sent byte totals. A host may be an IP address. Starting with version 0.1.10, a random browser session identifier and batch number let NetGreen acknowledge a batch once. The extension saves your measurement preference on the device. Pending batches, the identifier, and the batch number are held in browser session memory and clear when the browser closes. Version 0.1.9 used browser extension storage on this device for those batches and the profile identifier.

To group requests and determine sizes, the extension temporarily uses URLs, timing information, available headers and request-body size information. If the browser supplies form fields, the extension may calculate how many bytes the encoded form would use. This processing takes place in the browser. Full URLs, request contents, form values, and response bodies are excluded from the records sent to NetGreen. The resulting records contain no passwords or cookies.

In version 0.1.15, the extension estimates traffic from the HTTP and HTTPS requests the browser makes available. It uses resource timing, the encoded length of request paths and queries, and the sizes of uploads made with fetch and XMLHttpRequest. On YouTube it can also count the bytes added to audio and video buffers. Only the segment sizes are used for this measurement. The extension does not record audio or video. Site totals can differ from the browser's overall network traffic.

For the site list, version 0.1.15 can send the desktop app a 32 × 32 icon with the domain. It uses the browser's local favicon cache or an icon already available in the tab. The extension does not contact an external icon service. When it can identify a single matching YouTube video server, it can also send the app that server's IP address and the request start and end times to compare the transfer with local network counters. The address identifies the remote server. The extension does not use it to determine your location.

## Use and sharing

The extension uses this information to provide the website traffic report that you can open in NetGreen. It sends traffic records and, when available, the icons and server details described above to the NetGreen app on the same device through the browser's local Native Messaging channel. The publisher and third parties do not receive these records from the extension. The extension does not sell the records or use them for advertising, analytics services, or credit decisions. Measurement is available in regular browsing windows.

NetGreen Browser Traffic's use of information obtained from browser APIs adheres to the Chrome Web Store's [Limited Use requirements](https://developer.chrome.com/docs/webstore/program-policies/policies#limited-use).

## Retention and controls

NetGreen shows the most recent 30 calendar days of website measurements. During synchronization it removes older traffic records. Pausing stops new measurements. Removing the extension clears its browser-local settings and pending data. On Windows, NetGreen 0.17.24 and later store the delivered traffic records with AES-256-GCM encryption in a local SQLite database. Windows Data Protection protects the encryption key for the current Windows user. The app migrates existing website traffic records into the encrypted format during an upgrade. Earlier versions used SQLite in the current user's application data folder. To remove it when uninstalling NetGreen, select the option to remove local settings and history.

The NetGreen desktop app has its own [privacy policy](https://github.com/ivevkz/NetGreen/blob/main/PRIVACY.en.md) for its other features. Contact the publisher through [NetGreen support](https://github.com/ivevkz/NetGreen/issues).

---

# Политика конфиденциальности NetGreen Browser Traffic

15 декабря 2026 г. · ivevkz

NetGreen Browser Traffic измеряет трафик сайтов для приложения NetGreen. Расширение начинает учёт после нажатия **«Включить учёт»** и предоставления доступа к сайтам в браузере. Учёт можно приостановить в меню расширения.

## Какие данные обрабатываются

Расширение формирует дневные записи с доменом сайта, хостом запроса, названием браузера, числом запросов и объёмом принятого и отправленного трафика. Хост может быть IP-адресом. Начиная с версии 0.1.10 случайный идентификатор сеанса браузера и номер партии позволяют учесть каждую партию один раз. Расширение сохраняет настройку учёта на устройстве. Ожидающие партии, идентификатор и номер партии находятся в памяти браузера и очищаются при его закрытии. Версия 0.1.9 сохраняла эти партии и идентификатор профиля в локальном хранилище расширения.

Для привязки запроса к сайту и определения его размера расширение временно обрабатывает URL, время загрузки, доступные заголовки и сведения о размере тела запроса. Если браузер предоставляет поля формы, расширение может вычислить размер формы после кодирования. Эти вычисления выполняются в браузере. Полные URL, содержимое запросов, значения форм и тела ответов не входят в записи, которые получает NetGreen. В записываемых данных нет паролей и файлов cookie.

В версии 0.1.15 расширение оценивает трафик по доступным браузеру сведениям о запросах HTTP и HTTPS. Оно учитывает данные о загрузке ресурсов, длину закодированного пути и параметров запроса, а также размер данных, отправленных через fetch и XMLHttpRequest. На YouTube расширение также может считать байты, добавленные в буферы аудио и видео. Для этого замера нужны только размеры фрагментов. Расширение не записывает звук или видео. Сумма по сайтам может отличаться от общего трафика браузера.

Для списка сайтов версия 0.1.15 может передать приложению вместе с доменом значок размером 32 × 32 пикселя. Расширение берёт его из локального кэша значков браузера или из данных вкладки. Оно не обращается к сторонним сервисам за значками. Если расширение однозначно определило видеосервер YouTube, оно может передать приложению IP-адрес этого сервера и время начала и окончания запроса для сверки с локальными счётчиками трафика. Это адрес удалённого сервера. Расширение не использует его для определения вашего местоположения.

## Использование и передача

Расширение использует данные для отчёта о трафике сайтов в NetGreen. Через локальный канал Native Messaging приложение NetGreen на том же компьютере получает сводки и, при наличии, описанные выше значки и сведения о видеосервере. Издатель и третьи лица не получают эти записи от расширения. Оно не продаёт данные и не использует их для рекламы, сторонней аналитики или кредитных решений. Учёт доступен в обычных окнах браузера.

NetGreen Browser Traffic использует информацию, полученную через API браузера, в соответствии с [требованиями Limited Use](https://developer.chrome.com/docs/webstore/program-policies/policies#limited-use) магазина Chrome Web Store.

## Хранение и управление

NetGreen показывает замеры за последние 30 календарных дней. При синхронизации более старые записи трафика удаляются. Пауза прекращает новые замеры. Удаление расширения очищает его настройки и ожидающие отправки данные в браузере. В Windows приложение NetGreen версии 0.17.24 и новее сохраняет переданную статистику в локальной базе SQLite с шифрованием AES-256-GCM. Windows Data Protection защищает ключ для текущего пользователя Windows. При обновлении приложение переносит существующие записи в зашифрованный формат. В предыдущих версиях использовалась база SQLite в папке данных текущего пользователя. Чтобы очистить её при удалении NetGreen, выберите удаление локальных настроек и истории.

Другие функции приложения описаны в [политике конфиденциальности NetGreen](https://github.com/ivevkz/NetGreen/blob/main/PRIVACY.md). Написать издателю можно через [поддержку NetGreen](https://github.com/ivevkz/NetGreen/issues).
