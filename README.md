# kisp_pack

Ресурспак Kotyky is Power. Java 0.3.1 об’єднує моделі RecordingStudio та незмінені шейдери/шрифти/текстури Vystorm. Bedrock-пак 0.2.0 не змінено.

## Java з Vystorm Core

Потрібен RecordingStudio 0.6.3 і Vystorm Core 0.73.0-Vystorm-Core-26.2. RecordingStudio реєструє свої моделі через публічний API Vystorm. Один спільний ZIP передає тільки Vystorm, окремих повторних запитів студії немає.

У server.properties resource-pack та resource-pack-sha1 мають бути порожні; дивись server.properties.example. У plugins/vystorm_core/resource-pack.yml застосувати поля з java/vystorm-resource-pack.yml.example, зберігаючи решту конфіга. Потрібен звичайний рестарт Minecraft. Звір SHA-1 побудованого сервером пака з java/kisp_pack-vystorm.zip.sha1.

[Java ZIP](java/kisp_pack-vystorm.zip)

Для сервера використовуйте raw URL, закріплений на SHA коміту цієї версії; Minecraft кешує ZIP за SHA-1. При кожному новому підключенні клієнт усе одно має застосувати серверний пак, навіть коли файл уже збережений. Після зміни версії/активів Vystorm потрібно знову побудувати точний ZIP та оновити public-url. Архів скопійовано без змін з генератора Core на сервері; фактичне застосування після рестарту перевіряється окремо.

## Java без Vystorm

Окремий власний пак лишається в java/kisp_pack.zip (попередній тег v0.2.0), для нього використовується стандартний resource-pack у server.properties. Не вмикати одночасно обидві схеми видачі.

## Bedrock

Існуючі bedrock/kisp_pack.mcpack і geyser/kisp_pack.items.json версії 0.2.0 залишаються без змін. Пак видає Geyser; потрібен KispStudioGeyser 0.1.0. У цій версії новий Bedrock-пак не завантажується. Файли сторонніх паків зберігаються.

## Авторство

Власні моделі/механічні текстури RecordingStudio: MIT, дивись LICENSE. Матеріали Vystorm належать upstream-авторам, GNU LGPL v3: https://github.com/Vystorm/VystormCore. Їхні незмінені файли та повідомлення зберігаються в third-party/vystorm/b93257bd37fc79f164244c3913e753950098bd30 (LICENSE, COPYING, README.md). Вони не підпадають під MIT цього репозиторію. Спільний ZIP містить оригінальні shader/font/texture sources. Серверних конфігів, ключів, журналів та плагінів у репозиторії немає.

## Зміни 0.3.1

Оновлено лише два text.vsh від Core 0.73. Моделі та текстури студії не змінено. ZIP має точно відповідати SHA-1, який оголошує Core; старий URL після оновлення Core спричиняє FAILED_DOWNLOAD. Upstream: https://hangar.papermc.io/Vystorm/Vystorm-Core/versions/0.73.0-Vystorm-Core-26.2. Вихідні шейдери з ліцензійними заголовками включені в ZIP; умови GNU LGPL v3 та їхні повідомлення збережено.
