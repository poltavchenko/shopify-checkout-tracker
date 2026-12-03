---
layout: default
title: "Питання і відповіді"
lede: "Що відомо, що ні і що робити. Простою мовою, з джерелами."
lang: uk
slug: faq
permalink: /uk/faq/
alt: /faq/
---

## Відомо

<details markdown="1">
<summary>Що сталося?</summary>

У жовтні 2026 року в частині магазинів Shopify покупця після кліку на Checkout перенаправляли на підроблену сторінку оплати на іншому домені. Там збирали дані картки, а потім повертали покупця на справжній checkout. Джерела: [Roman Zipp](https://romanzipp.com/blog/shopify-hit-with-phishing-attack), [Very Bad Panda](https://verybadpanda.dev/blog/fake-register-shopify-checkout-hijack/).

</details>

<details markdown="1">
<summary>Shopify зламали?</summary>

Описані атаки працювали на вітринах через сторонні застосунки і перенаправляли покупців на сторонні сторінки замість справжнього checkout Shopify. Це не встановлює, чи була скомпрометована інфраструктура Shopify. Ми не перевіряли її незалежно; станом на 21.10.2026 не знайшли окремої заяви Shopify для мерчантів про цей інцидент підміни checkout. Джерела: [Zipp](https://romanzipp.com/blog/shopify-hit-with-phishing-attack), [Swym](https://www.getswym.com/resources/security-response).

</details>

<details markdown="1">
<summary>Як код потрапляв у магазин?</summary>

У підтверджених випадках через налаштування застосунку: поле на кшталт "custom JS", яке застосунок отримує зі свого сервера і виконує на сторінці. Код теми при цьому міг лишатися чистим. Джерела: [Zipp](https://romanzipp.com/blog/shopify-hit-with-phishing-attack), [зведення заяв](https://romanzipp.com/blog/statements-from-companies-involved-in-shopify-checkout-hijack).

</details>

<details markdown="1">
<summary>Які застосунки підтвердили інцидент?</summary>

Щодо жовтневих перенаправлень на фальшивий checkout: Hulk Product Options, Selleasy і Swym Wishlist Plus. Qikify та [Fast Bundle](https://fastbundle.co/updates-on-security-attack/) опублікували звіти про окремі липневі інциденти. Orichi повідомила про окремий випадок у вересні. Aftersell повідомив про окремий жовтневий інцидент і заявив, що фішингу не було. Повний список зі статусами дивіться в [трекері]({{ '/uk/tracker/' | relative_url }}).

</details>

<details markdown="1">
<summary>Чому я тестую і нічого не бачу?</summary>

Скрипт, який дослідив Zipp, після перенаправлення ставить позначку в сесії браузера, тому повторний тест у тій самій сесії може нічого не показати. Тестуйте щоразу в новому приватному вікні. Інші скрипти можуть поводитися інакше. Джерело: [Zipp](https://romanzipp.com/blog/shopify-hit-with-phishing-attack).

В окремому дослідженні магазинів на різних платформах [Guardio Labs](https://site.guard.io/labs/cartjacked---one-in-195-online-shops-we-scanned-was-hijacked) виявила, що деякі атаки проявлялися лише для певних профілів відвідувачів. Один чистий візит не виключає атаки. Дослідження не пов’язує ці випадки із застосунками цього трекера.

</details>

<details markdown="1">
<summary>Замовлення виглядають нормально. Значить, усе добре?</summary>

Не обов'язково. Після підробленої сторінки покупця повертали на справжній checkout, тож замовлення в адмінці могли виглядати звично. Джерело: [Shopify Community 700903](https://community.shopify.com/t/customers-redirected-to-cloned-checkout-that-captures-card-details-anyone-else-affected/700903).

</details>

<details markdown="1">
<summary>Застосунок, який я використовую, зняли з App Store. Мене зламали?</summary>

Саме по собі зняття нічого не доводить. [HeyApps показує {{ site.data.heyapps.counts.delisted }} знятих застосунків у знімку каталогу]({{ '/uk/apps/' | relative_url }}) від {{ site.data.heyapps.captured_local }}, серед них навіть застосунок самого Shopify. Зняття також не видаляє застосунок з вашого магазину. Пройдіть чекліст і напишіть вендору. Джерела: [HeyApps](https://heyapps.dev/apps/delisted?sort=reviews), [Taylor Page](https://www.linkedin.com/posts/tr-page_ive-been-slow-to-say-much-about-the-shopify-activity-7518335672353726464-7KxG).

</details>

<details markdown="1">
<summary>Видалити застосунок про всяк випадок?</summary>

Спершу напишіть вендору. FAQ Swym від 20.10 каже, що пауза доступу не видаляє списки бажань. 27.10 о 14:41 UTC Swym повідомив про відкритий доступ для всіх магазинів мерчантів і аудит третьою стороною. Boost просить не видаляти і не перевстановлювати застосунок. На час перевірки тимчасово вимкніть підозрілий app embed у редакторі теми. Джерела: [Swym FAQ](https://www.getswym.com/resources/wishlist-plus-incident-faq), [статус Swym](https://status.getswym.com/), [статус Boost](https://status.boostcommerce.net).

</details>

<details markdown="1">
<summary>Що зробив Shopify?</summary>

У жовтні Shopify випустив [перевірку безпеки для розробників](https://shopify.dev/changelog/blog/build-more-secure-apps-with-shopify-s-ai-toolkit-security-check) і [нові рекомендації](https://shopify.dev/changelog/blog/securing-your-app-together).

Shopify переніс перший строк подання декларацій мережевого доступу на **08.12.2026**. Із цієї дати Shopify відхилятиме розгортання та подання в App Store публічних застосунків, які підпадають під вимогу й не подали декларацію. З 01.01.2027 Shopify зніматиме їх і блокуватиме нові встановлення. Наявні встановлення працюватимуть. Для кастомних застосунків, які підпадають під вимогу й встановлюються поза організацією розробника, Shopify відхилятиме розгортання з 08.12 і блокуватиме зовнішні встановлення з 01.01, доки всі такі застосунки не задекларують доступ. [Shopify changelog](https://shopify.dev/changelog/posts/network-access-declarations-are-now-required-for-apps-that-run-on-the-online-store)

**01.12.2026.** Shopify вимагає офлайн-токени з обмеженим строком дії для запитів до Admin API від нових кастомних застосунків, зокрема створених мерчантами. Кастомні застосунки, створені до цієї дати, можуть зберегти наявні офлайн-токени. [Shopify changelog](https://shopify.dev/changelog/posts/expiring-offline-access-tokens-required-for-new-custom-apps-as-of-december-1-2026)

Із 20.11.2026 правило Shopify вимагає перелік дозволених IP-адрес для публічних застосунків, які використовують Admin API. Без цього переліку Shopify знімає їх з App Store, блокує нові встановлення і позначає в Settings > Apps. Наявні встановлення працюють. Це одна з можливих причин зняття. Причину для окремих застосунків трекер не встановлює. [Shopify App Security](https://shopify.dev/docs/apps/build/security)

Окремий строк Shopify, 01.01.2027, стосується публічних застосунків із безстроковими офлайн-токенами. За календарем Shopify, такі застосунки знімуть з App Store і заблокують нові встановлення. Наявні встановлення на цьому етапі працюватимуть. [Календар Shopify App Security](https://shopify.dev/docs/apps/build/security#timeline)

</details>
<details markdown="1">
<summary>Магазин питає «Are you sure you want to leave?» при кліку на зовнішнє посилання. Мене зламали?</summary>

Саме по собі ні. За оновленням Shopify від 23.10, посилання на визначені ним шкідливі сайти блокуються, підозрілі сайти можуть викликати підтвердження, інші відкриваються прямо. Саме вікно не доводить злам або безпеку сайту призначення. Винятки включають домени магазину та їхні піддомени в адмінці, checkout, сторінки Shopify і популярні соцмережі.

Перевірте випадки, коли вікно називає незнайомий сайт або з’являється на кнопці, яка має лишати покупця в магазині, наприклад «Додати в кошик» чи Checkout. Перегляньте нещодавно встановлені або оновлені застосунки та код теми. Напишіть у Shopify Support, додайте сторінку, названий сайт і скриншот. Shopify каже, що захист увімкнено для всіх онлайн-магазинів; незалежно охоплення і зв’язок з інцидентом не перевірені. Джерела: [Shopify changelog](https://changelog.shopify.com/posts/new-protection-against-unexpected-redirects), [довідка Shopify](https://help.shopify.com/en/manual/online-store/menus-and-links/leave-store-confirmation).

Shopify описує **Online Store > Preferences > Trusted domains** для відомих вам зовнішніх сайтів. Запис охоплює і піддомени. Підтвердження може з’явитися, якщо браузер не показує, що покупець перейшов за посиланням із вашого магазину. [Довідка Shopify](https://help.shopify.com/en/manual/online-store/menus-and-links/leave-store-confirmation#manage-trusted-domains)

</details>

## Невідомо

- Як саме код потрапив у кожен застосунок і чи це одна кампанія.
- Повний список застосунків і скільки магазинів постраждало.
- Чому зняли більшість застосунків з App Store.
- Звідки перенаправлення в частині магазинів, де жоден відомий застосунок не встановлений.

## Якщо щось знайшли

1. Не вводьте дані на підозрілій сторінці і не відкривайте фішингові домени.
2. Збережіть докази: скриншоти, повну адресу сторінки, дату і час, які застосунки і app embeds увімкнені.
3. Тимчасово вимкніть підозрілі app embeds або закрийте вітрину паролем.
4. Напишіть у Shopify Support і вендору застосунку. Попросіть письмово вікно інциденту, код, який виконувався, і домени.
5. Зверніться до платіжного провайдера. Якщо дані покупців могли потрапити до третіх осіб, разом з юристом оцініть обов'язки щодо повідомлення (у ЄС це ст. [33](https://eur-lex.europa.eu/eli/reg/2016/679/) і [34](https://eur-lex.europa.eu/eli/reg/2016/679/) GDPR).

## Покупцям

Якщо ви вводили дані картки на сторінці оплати з незнайомою адресою, зверніться до свого банку. Swym пише, що оплати через Shop Pay, PayPal, Google Pay та подібні гаманці в їхньому інциденті не постраждали так само, як ручне введення картки. Джерело: [зведення заяв](https://romanzipp.com/blog/statements-from-companies-involved-in-shopify-checkout-hijack).
