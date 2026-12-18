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
| `bmw-f30.glb` | BMW 3 Series (F30) | F30, F34 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-3-series-vi-f30-b94e907d247e4ade964f613d17293b31) |
| `bmw-f31.glb` | BMW 3 Series Touring (F31) | F31 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-3-series-mk6-f31-2011-2018-c1cb4e1ba20d423492d23a10106e499c) |
| `bmw-f32.glb` | BMW 4 Series (F32) | F32, F33, F36 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-4-series-f32-2013-2020-8db7d0707a6b4ffc85f81c5e7feb0633) |
| `bmw-f80.glb` | BMW M3 (F80) | F80 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-m3-f80-2013-2019-2b78bdc540e24cde960c35543639cca0) |
| `bmw-f10.glb` | BMW 5 Series (F10) | F10 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-5-series-f10-2010-2017-9eac54389f0541aba2dfd9c30d1cd5b7) |
| `bmw-f06.glb` | BMW 6 Series Gran Coupe (F06) | F06, F12 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-6-series-gran-coupe-f06-2011-2019-a6249c8c1af04e4d9c896de36ce01676) |
| `bmw-f13.glb` | BMW M6 (F13) | F13 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-6-series-m6-mk2-f13-2010-2018-42fa4d2905654461a436d1b1349c6b7c) |
| `bmw-f01.glb` | BMW 7 Series (F01/F02) | F01, F02 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-serii-7-v-f01f02-2008-2015-f9fb169356a9460b8b3ac2382f22bc67) |
| `bmw-f15.glb` | BMW X5 (F15) | F15, F85 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-x5-mk3-f15-2013-2018-54020f5b85f94db1b0f2cc2a0b7de425) |
| `bmw-f86.glb` | BMW X6 M (F86) | F86, F16 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-x6m-f86-2014-2019-62573284436f4a1aad5137682c409a90) |
| `bmw-f46.glb` | BMW 2 Series Gran Tourer (F46) | F46 | Merc_TV | [Sketchfab](https://sketchfab.com/3d-models/bmw-f46-2014-2022-28122bd30d8c4a1bb3984e2892e65eb2) |
