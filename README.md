# MeshCore Companion — Android releases

Публичный дистрибутив Android-приложения **MeshCore Companion**: манифест обновлений и APK через GitHub Releases.

Исходный код: [gitlab.com/TERMIN36/meshcore-companion](https://gitlab.com/TERMIN36/meshcore-companion)

## Манифесты обновлений

В приложении (Настройки → Приложение, только Android) выбирается канал:

| Канал | Файл |
|-------|------|
| Stable | `https://raw.githubusercontent.com/TERMIN36/MeshCore-Companion/main/latest.json` |
| Beta | `https://raw.githubusercontent.com/TERMIN36/MeshCore-Companion/main/beta.json` |

Поля:

| Поле | Описание |
|------|----------|
| `version` | Semver `x.y.z` (как `FLUTTER_BUILD_NAME`) |
| `build` | Номер сборки (как число после `+` в `pubspec.yaml`) |
| `androidApkUrl` | Прямая HTTPS-ссылка на APK (обычно asset GitHub Release) |
| `releaseNotes` | Опционально, текст в баннере в приложении |
| `minVersion` | Опционально; если установленная версия ниже — баннер «обязательного» вида |

Пока нет опубликованного Release, `androidApkUrl` может отсутствовать — клиент просто не покажет баннер обновления.

## Скачать APK

Откройте [Releases](https://github.com/TERMIN36/MeshCore-Companion/releases) и возьмите последний `MeshCoreCompanion-x.y.z.apk`.

Инструкция для maintainers (из монорепо): `docs/release/PUBLISH.md` в [meshcore-companion](https://gitlab.com/TERMIN36/meshcore-companion).

## Лицензия

Та же, что у основного проекта Companion (см. репозиторий с исходниками).