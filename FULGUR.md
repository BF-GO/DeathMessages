# Fulgur: DeathMessages

Это форк [Winds-Studio/DeathMessages](https://github.com/Winds-Studio/DeathMessages), основанный на версии `1.5.0-SNAPSHOT`, которая установлена на vanilla-сервере. Встроенные YAML-ресурсы исходников были сверены с серверным JAR перед изменением.

В `core/src/main/resources/PlayerDeathMessages.yml` находятся 2326 активных русских вариантов гибели игроков. `Messages.yml` содержит русские названия мобов и блоков, сообщения команд, консоли и Discord. Также переведены `EntityDeathMessages.yml`, видимое имя скрытого игрока в `Settings.yml`, описания команд в `plugin.yml` и сообщения, заданные непосредственно в Java.

Сборка на Java 21: `./gradlew clean :core:shadowJar`. Итоговый JAR создаётся в `core/build/libs/`. Установленный на сервере JAR не обновляется автоматически из этого репозитория.

Если сервер уже содержит `plugins/DeathMessages/*.yml`, плагин читает существующие файлы. При установке этого форка проверьте, что `plugins/DeathMessages/PlayerDeathMessages.yml` и `Messages.yml` остались русскими. Встроенные файлы форка служат шаблоном для отсутствующих конфигов и источником новых ключей при синхронизации.
