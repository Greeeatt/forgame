# ForGame Crosshair

Нативное Android-приложение на Kotlin для персонального экранного прицела поверх совместимых приложений и игр.

## Проект

Исходный проект Android Studio находится в архиве [forgame-project.tar.xz](./forgame-project.tar.xz). Распакуйте его и откройте каталог `forgame` в Android Studio.

- Kotlin + Android SDK, собственный Canvas renderer.
- Прозрачный `TYPE_APPLICATION_OVERLAY` с `FLAG_NOT_TOUCHABLE`.
- Настройка геометрии, цвета, обводки, свечения, центральной точки и положения.
- Локальные профили и тестовые фоны.
- Минимальные runtime-разрешения; регистрация, интернет, root и Accessibility Service не нужны.

## Сборка

Требуются JDK 17, Android SDK Platform 36 и Gradle 8.13.

```bash
tar -xJf forgame-project.tar.xz
cd forgame
gradle :app:assembleDebug
```

Debug APK создаётся в `forgame/app/build/outputs/apk/debug/app-debug.apk`.

GitHub Actions workflow `Android debug APK` собирает debug APK и публикует его как artifact `forgame-debug-apk`. APK появится во вкладке Actions только после успешного завершения сборки.

## Ограничения

Android 12+ применяет системный предел прозрачности к неточным (untrusted) overlay-окнам, через которые передаются касания. Приложение использует один touch-through overlay и получает предел из Android API. Оно не отключает правила ОС и не обходит защиту игр. Некоторые игры могут скрывать сторонние overlay или не поддерживать их в полноэкранном режиме.

В проекте есть статические проверки структуры и манифеста. Успешная компиляция, установка, передача касаний, расход RAM и длительный тест на физическом Tecno Spark Go 2024 пока не подтверждены. Версия Android/HiOS конкретного телефона отображается внутри приложения и должна проверяться на самом устройстве.
