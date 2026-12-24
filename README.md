<p align="center">
  <a href="https://www.aseprite.org/"><img src="https://aseprite.org/assets/images/header-logo.png" width="566" alt="Aseprite"></a>
</p>

<h1 align="center">Автосборка Aseprite</h1>

<p align="center">
  GitHub Actions собирает Aseprite из официальных исходников для Windows и Linux.<br>
  <strong>Неофициальные сборки только для личного использования.</strong>
</p>

<p align="center">
  <a href="https://github.com/cryals/aseprite/actions/workflows/build-all-platforms.yml"><img src="https://github.com/cryals/aseprite/actions/workflows/build-all-platforms.yml/badge.svg" alt="Статус сборки Windows и Linux"></a>
</p>

## <img src="https://raw.githubusercontent.com/aseprite/aseprite/main/data/icons/ase24.png" alt=""> Обновления

Каждый день в **00:00 UTC** CI проверяет [последний релиз Aseprite](https://github.com/aseprite/aseprite/releases/latest). Если в этом репозитории ещё нет релиза с таким тегом, CI запускает обе сборки параллельно.

После успешной сборки для обеих платформ CI прикрепляет файлы к [релизу с тем же тегом](https://github.com/cryals/aseprite/releases).

| Платформа | Портативный архив | Установочный пакет |
| :--- | :--- | :--- |
| **Windows x64** | `.zip` | - |
| **Linux x64** | `.tar.gz` | `.deb` |

## <img src="https://raw.githubusercontent.com/aseprite/aseprite/main/data/icons/doc32.png" width="24" alt=""> Ручная сборка

В [GitHub Actions](https://github.com/cryals/aseprite/actions/workflows/build-all-platforms.yml) нажмите **Run workflow**. Укажите тег в поле `aseprite_version` или оставьте его пустым для последнего релиза. При ручном запуске CI соберёт Aseprite для обеих платформ заново, даже если релиз уже есть.

---

<p align="center">
  <a href="https://github.com/aseprite/aseprite">Исходный код Aseprite</a> ·
  <a href="https://www.aseprite.org/docs/">Документация</a> ·
  <a href="https://www.aseprite.org/buy/">Купить Aseprite</a>
</p>
