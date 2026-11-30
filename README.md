# kisp_pack

Спільний ресурспак **Kotyky is Power** для Java і Bedrock. Версія **0.2.0**.

- [Java ZIP](https://raw.githubusercontent.com/FunkyPotato7/kisp_pack/v0.2.0/java/kisp_pack.zip) — Minecraft Java 26.3, формат 97.1.
- [Bedrock MCPACK](https://raw.githubusercontent.com/FunkyPotato7/kisp_pack/v0.2.0/bedrock/kisp_pack.mcpack) — видається Geyser при вході.
- [Мапінги предмета](geyser/kisp_pack.items.json).

Пак містить модель Студії запису: верх із текстурою боків jukebox, гніздо для пластинки, чорне заглиблення та виступні червону/зелену кнопки. Геометрія однакова для обох видань. Bedrock має окрему 3D-модель у світі, модель у руці та іконку інвентарю.

## Автоматична видача

Для Java застосувати параметри з [server.properties.example](server.properties.example). Посилання прив'язане до версії; URL і SHA1 при оновленні змінюються разом.

Для Bedrock файл kisp_pack.mcpack покласти у plugins/Geyser-Spigot/packs, а kisp_pack.items.json — у plugins/Geyser-Spigot/custom_mappings. Наявні сторонні пакети зберегти. Параметри gameplay.enable-custom-content та gameplay.force-resource-packs мають бути true. Geyser сам передає пакет клієнту; окремий HTTP-сервіс на Minecraft-машині не потрібен.

Для появи моделі у світі потрібні RecordingStudio 0.5.0 і Geyser-адаптер KispStudioGeyser 0.1.0 (встановлюється у plugins/Geyser-Spigot/extensions). Сам MCPACK не реалізує трансляцію Java display entities. Після встановлення потрібен повний коректний перезапуск, не /reload.

## Сумісність

Адаптер перевірено проти Geyser 2.12.1-b1308. Пройдено 42 тести основного плагіна, 7 тестів адаптера і перевірку зворотного перетворення всіх 32 кубів та UV. Підтримано 22 типи пластинок. Це локальні перевірки; візуальну перевірку на реальному телефоні ще не виконано.

Використовуються лише власні namespace kisp_pack і recordingstudio. Рідні текстури Minecraft посилаються на ресурси клієнта та не включені в пак. Адмінка, паролі, SSH-ключі й серверні дані в цьому репозиторії відсутні. Ліцензія власних моделей і текстур — MIT.
