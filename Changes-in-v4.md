[Skipt to english version](#changes-in-version-04)
# Изменения в версии 0.4
1. RSA заменён на [ECC](http://en.wikipedia.org/wiki/Elliptic_curve_cryptography). Старые ключи перестанут работать. Старая пара пароль+число будут выдавать новый ключ (с новым айдентиконом).
2. "Магическое число" заменено на "Соль". "Соль" может быть любой длинны и содержать не только цифры
3. Полностью переработан криптоконтейнер. Теперь извлечь из него какие-либо данные можно только если он предназначается вам.
4. Улучшена стеганография. Теперь если сообщение отправлено не вам, доказать что стеганография есть в картинке становится довольно тяжело.
5. Больше не будет сообщений **"NOT FOR YOU! CAN'T BE DECODED!"**. Сообщение или расшифровывается и показывается, или ничего не видно (как будто картинка пустая).
6. Добавлены Бродкасты - сообщения которые видны **всем** пользователям скрипта.

Через несколько дней эта версия будет доступна для автоматического обновления. Будьте готовы к тому, что ваши контакты очистятся и их придётся собирать заново (смигрировать старые контакты в новую версию возможности нет).


# Changes in version 0.4
1. RSA replaced with [ECC](http://en.wikipedia.org/wiki/Elliptic_curve_cryptography). Old keys will not work in new version. Old password+number will generate new key (with new identicon)
2. "Magic number" is replaced with "Salt". "Salt" can be any length and contain not only numbers.
3. Complete rework of cryptocontainer. If you have no key from message, you can't get any info from it.
4. Better steganography. If you have no key from message it will be hard to tell what image contains hidden message or not.
5. No more **"NOT FOR YOU! CAN'T BE DECODED!"** messages. If you can't decode message you will see nothing (just like from clean image).
6. Broadcast - messages what can be decoded by **anyone** who have DDT script.

Within several days this new version will be available for automatic update. Be prepared to lost all your contacts - you must collect them again. (there is no possibility to migrate old contacts to new version)