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

Лицензии и авторы указаны в таблице (CC BY, CC BY-SA, CC BY-NC, CC BY-NC-SA). Модели с NC — только некоммерческое использование; репозиторий и приложение бесплатные. Изменения: упрощение геометрии до ~150 тыс. треугольников, текстуры уменьшены до 512 px, сетки объединены по материалам, пересчитаны нормали. Модели для кузовов-родственников (например F87 → файл F22) используют тот же файл.

| Файл | Модель | Кузова | Автор | Лицензия | Источник |
|---|---|---|---|---|---|
| `bmw-f10.glb` | BMW 5 Series (F10) | F10 | Merc_TV | CC BY 4.0 | [Sketchfab](https://sketchfab.com/3d-models/bmw-5-series-f10-2010-2017-9eac54389f0541aba2dfd9c30d1cd5b7) |
| `bmw-f46.glb` | BMW 2 Series Gran Tourer (F46) | F46 | Merc_TV | CC BY 4.0 | [Sketchfab](https://sketchfab.com/3d-models/bmw-f46-2014-2022-28122bd30d8c4a1bb3984e2892e65eb2) |
| `bmw-f01.glb` | BMW 7 Series (F01) | F01, F02 | Car2022 | CC BY 4.0 | [Sketchfab](https://sketchfab.com/3d-models/bmw-7-series-sedan-f01-ae06612d010344ea90d958b0af38deb7) |
| `bmw-f06.glb` | BMW 6 Series Gran Coupe (F06) | F06 | supercarmodels | CC BY 4.0 | [Sketchfab](https://sketchfab.com/3d-models/2015-bmw-6-series-gran-coupe-f06-87dedbcfccaf4a77a22637f1af50a133) |
| `bmw-f13.glb` | BMW M6 Coupe (F13) | F13, F12 | Car2022 | CC BY-SA 4.0 | [Sketchfab](https://sketchfab.com/3d-models/bmw-m6-coupe-f13-7ce498e8b9d74fd5afd362b95aa980ce) |
| `bmw-f15.glb` | BMW X5 (F15) | F15, F85 | ddiaz-design | CC BY-NC-SA 4.0 | [Sketchfab](https://sketchfab.com/3d-models/2015-bmw-x5-a2e7d663902e4be7bd170fdb9f333ad8) |
| `bmw-f16.glb` | BMW X6 (F16) | F16, F86 | ddiaz-design | CC BY-NC-SA 4.0 | [Sketchfab](https://sketchfab.com/3d-models/2015-bmw-x6-f16-3e1551da01db4bfbb1ff6aa765cb4ff3) |
| `bmw-f30.glb` | BMW 3 Series (F30) | F30, F35 | superscriptdev2 | CC BY 4.0 | [Sketchfab](https://sketchfab.com/3d-models/bmw-f30-3426109189ae47c8a61f0214ee3acd33) |
| `bmw-f31.glb` | BMW 3 Series Touring (F31) | F31 | supercarmodels | CC BY 4.0 | [Sketchfab](https://sketchfab.com/3d-models/2014-bmw-3-series-f31-71746440f98d48ca9ea41ceeaa3504c7) |
| `bmw-f32.glb` | BMW 4 Series Coupe (F32) | F33, F36 | Game_mode | CC BY-NC 4.0 | [Sketchfab](https://sketchfab.com/3d-models/2015-bmw-4-series-435i-m-sport-coupe-f32-46f6d79ba7824f468010c7e6397caab4) |
| `bmw-f20.glb` | BMW M140i (F20) | F20, F21 | ddiaz-design | CC BY 4.0 | [Sketchfab](https://sketchfab.com/3d-models/2018-bmw-m140i-24f09cc46773424fb2a3922427f1c37d) |
| `bmw-f22.glb` | BMW M235i Coupe (F22) | F22, F23 | ddiaz-design | CC BY-NC-SA 4.0 | [Sketchfab](https://sketchfab.com/3d-models/2014-bmw-m235i-coupe-a347df8f1ba8404fabe46d87f8f8430b) |
| `bmw-f80.glb` | BMW M3 (F80) | F80 | tangwang920 | CC BY 4.0 | [Sketchfab](https://sketchfab.com/3d-models/2015-bmw-m3-f80-54b1070f2cda4dd4bd241d50bf9b2f6c) |
| `bmw-f87.glb` | BMW M2 Competition (F87) | F87 | Car2022 | CC BY 4.0 | [Sketchfab](https://sketchfab.com/3d-models/bmw-m2-competition-f87-fabdf303e9ee4d4d83c2f302cf78d2ce) |
