# Технический долг

[English](Technical-Debt)

## Генератор может зависнуть при обрыве TCP

**Статус:** Открыт · [Generator node #9](https://github.com/kshakirov/topological-pipeline/issues/9)

Если TCP-соединение закрывается при заполненном окне pending, генератор может продолжить ждать GLOBAL_ACK, который уже не придёт. Читатель ACK должен сообщить рантайму об EOF или окончательной ошибке чтения, чтобы генератор завершился, не дожидаясь освобождения окна. Переподключение и повторные отправки сюда не входят.

Критерий проверки: оборвать TCP при полном окне pending и убедиться, что рантайм генератора завершается, не получив ACK.

## Отложенные проверки и актуализация тикетов

- [#7](https://github.com/kshakirov/topological-pipeline/issues/7) — проверить GLOBAL_ACK на ветвящейся цепочке; обновить описание DATA под UUID.
- [#8](https://github.com/kshakirov/topological-pipeline/issues/8) — проверить длины больше 255 и неполный заголовок следующего кадра; обновить описание DATA под UUID.
- [#9](https://github.com/kshakirov/topological-pipeline/issues/9) — проверить ACK не по порядку и DATA без BEGIN при uuid.Nil.
- [#1](https://github.com/kshakirov/topological-pipeline/issues/1) — разобрать старый список и выделить ещё актуальные задачи.
