# Вики по odc-kotlin-core

(!) **Планируется переписать ядро с Kotlin на C. Пока работаем с этим ядром**

## Бизнес-процессы
Краткое описание взаимодействия: https://github.com/kib-sources/odc-kotlin-core

## Формальная математика

Ниже описан процесс формального мат.аппарата

Любая подпись имеет вид:

```kotlin
val hashValue = someHash(a1, a2, ..., aN)
val signature = Crypto.signature(hashValue, somePrivateKey)
```

Проверка подписи имеет вид:
```kotlin
val hashValue = someHash(a1, a2, ..., aN)
if (Crypto.verifySignature(hashValue, signature, somePublicKey) == false)
   throw Exception("Какая-то ошибка")
```

Смотри:
* example1 -- инициализация купюры и блокчейна для купюры
* example2 -- Передача от Алисы Бобу

Исходники прокоментированы, проблем не должно возникнуть.



