# Каталог 3D-моделей

Откуда берётся 3D-модель, по порядку:
1. Своя модель пользователя (импорт GLB в приложении).
2. Модель из каталога, подходящая по кузову, если она уже скачана.
3. Встроенная модель `app/src/main/assets/models/base.glb`: работает без сети.
4. Универсальная модель из каталога (`body: "*"`).

Каталог берётся из публичного репозитория `Pa1ochka/BMW-Light-Show-models` (`manifest.json` в корне ветки main), токен не нужен. Файлы моделей лучше класть в Releases этого репозитория. Если публичного каталога нет (404), приложение читает этот файл из основного репозитория через GitHub-токен.

Приложение проверяет size и sha256 каждой модели. Поля: id, name, body (F32/F82 или *), author, license, source, url (только github.com, raw.githubusercontent.com, objects.githubusercontent.com, release-assets.githubusercontent.com), size, sha256.

GLB: glTF 2.0, один буфер, встроенные текстуры, до 20 МБ, до 1 млн треугольников. Узлы LIGHT_ (LIGHT_HALO_L, LIGHT_TAIL_L, LIGHT_BROW_L, LIGHT_TAIL_STRIP_L) или TURN/LOW/HIGH связываются со светом; иначе показываются расчётные передние излучатели.

Не добавлять игровые рипы (Assetto Corsa, Forza, NFS и т.п.) и модели без права распространения. Для CC BY указывайте автора и ссылку; CC BY-NC — только некоммерчески.

## Модели в этом репозитории

Все модели — лицензия [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), авторы указаны ниже. Изменения: упрощение геометрии до ~150 тыс. треугольников, текстуры уменьшены до 512 px, сетки объединены по материалам, пересчитаны нормали. Модели для кузовов-родственников (например F87 → файл F22) используют тот же файл.

| Файл | Модель | Кузова | Автор | Источник |
|---|---|---|---|---|
| `bmw-f20.glb` | BMW 1 Series (F20) | F20 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-1-series-mk2-f20-2011-2019-ec91e167beb347b7a962fed023c2fd2d) |
| `bmw-f22.glb` | BMW M2 (F22/F87) | F22, F87 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-m2-mk1-f22-2016-2022-da0f4f1ba91c41af81ee513727323906) |
| `bmw-f80.glb` | BMW M3 (F80) | F80 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-m3-f80-2013-2019-2b78bdc540e24cde960c35543639cca0) |
| `bmw-f10.glb` | BMW 5 Series (F10) | F10 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-5-series-f10-2010-2017-9eac54389f0541aba2dfd9c30d1cd5b7) |
| `bmw-f46.glb` | BMW 2 Series Gran Tourer (F46) | F46 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-f46-2014-2022-28122bd30d8c4a1bb3984e2892e65eb2) |
