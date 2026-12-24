# Памятка: Unity + Blender

> **Оглавление**
> 1. [Как устроен Unity](#1-как-устроен-unity)
> 2. [Подготовка проекта](#2-подготовка-проекта)
> 3. [Blender: моделирование под Unity](#3-blender-моделирование-под-unity)
> 4. [Материалы и текстуры](#4-материалы-и-текстуры)
> 5. [Экспорт из Blender в Unity](#5-экспорт-из-blender-в-unity)
> 6. [Импорт в Unity](#6-импорт-в-unity)
> 7. [Префабы, коллайдеры, физика](#7-префабы-коллайдеры-физика)
> 8. [Скрипты: с чего начать](#8-скрипты-с-чего-начать)
> 9. [Управление объектами из кода](#9-управление-объектами-из-кода)
> 10. [Ввод: новое и старое](#10-ввод-новое-и-старое)
> 11. [UI](#11-ui)
> 12. [Звук, эффекты, свет, анимация](#12-звук-эффекты-свет-анимация)
> 13. [Оптимизация](#13-оптимизация)
> 14. [Сборка билда](#14-сборка-билда)
> 15. [Типовые ошибки и решения](#15-типовые-ошибки-и-решения)
> 16. [Горячие клавиши](#16-горячие-клавиши)
> 17. [Сквозной пример: «бочка» от Blender до выстрела](#17-сквозной-пример-бочка-от-blender-до-выстрела)

---

## 1. Как устроен Unity

| Понятие | Что значит |
|---|---|
| **Scene (сцена)** | Отдельный уровень/локация. Всё в игре живёт в сценах. |
| **GameObject** | Пустой контейнер (объект) на сцене. Сам по себе ничего не умеет. |
| **Component (компонент)** | Кирпичик поведения: `Transform`, `MeshRenderer`, `Collider`, `Rigidbody`, ваши скрипты. Логика = набор компонентов на GameObject. |
| **Prefab (префаб)** | Шаблон объекта в `Assets`: его можно переиспользовать и инстанциировать из кода. |
| **ScriptableObject** | «Ассет с данными»: настройки оружия, предметы, таблицы. Не живёт на сцене. |
| **Assets** | Все ресурсы проекта (модели, текстуры, скрипты, сцены). |
| **Package** | Подключаемая библиотека (Input System, Cinemachine, TextMeshPro и т.д.). |

### Система координат и единицы

| | Unity | Blender |
|---|---|---|
| Ось вверх | **Y** | **Z** |
| Вперёд | **+Z** | **−Y** (вид «Front», Numpad 1) |
| Вправо | +X | +X |
| Руки | левая | правая |
| Единица | 1 unit = **1 метр** | 1 unit = **1 метр** (при Unit Scale 1.0) |

Правило: **в Blender персонаж/техника смотрит в −Y**, тогда после экспорта FBX он смотрит в **+Z** в Unity. Кубик Unity — 1 м, стартовый куб Blender — 2 м: это нормально, просто проверяйте масштаб.

### Ключевые окна Unity

- **Scene** — редактирование сцены (сверху вниз: сцена, редактор).
- **Game** — вид из камеры, то, что увидит игрок.
- **Hierarchy** — дерево объектов сцены.
- **Project** — файлы в `Assets`.
- **Inspector** — свойства выделенного объекта/ассета.
- **Console** — ошибки и `Debug.Log` (открыть: `Ctrl+Shift+C`).
- **Animator / Animation** — стейт-машины и клипы анимации.
- **Profiler** (`Ctrl+7`) — производительность: CPU, GPU, память, физика.
- **Frame Debugger** (`Window → Analysis → Frame Debugger`) — почему много draw call.

### Режимы игры

`Ctrl+P` — Play/Stop. `Ctrl+Shift+P` — Pause. `Ctrl+Alt+P` — шаг по кадру. Пока горит Play, **изменения на сцене не сохраняются** — копируйте значения, если настроили что-то вручную.

---

## 2. Подготовка проекта

1. **Unity Hub → New project → шаблон `Universal 3D` (URP)**. URP — универсальный рендер (ПК, мобилки, консоли). Не смешивайте Built-in и URP: шейдеры у них разные (см. ошибку «розовые материалы»).
2. Пакеты через **Window → Package Manager**:
   - `Input System` — современный ввод (обязательно);
   - `TextMeshPro` — красивый текст (в Unity 6 встроен в UI);
   - `Cinemachine` — камеры;
   - `AI Navigation` — NavMesh для NPC;
   - `ProBuilder` — быстрое «серое» моделирование уровней прямо в Unity;
   - `URP` → Volume/Post-processing встроены.
   - `Splines`, `Timeline`, `Recorder` — по мере надобности.
3. **Edit → Project Settings**:
   - `Player → Active Input Handling` = `Input System Package (New)` или `Both` (если используете старые `Input.GetAxis`).
   - `Quality → Skin Weights` = `4 Bones` (максимум влияния костей на вершину).
   - `Tags and Layers` — завести слои `Player`, `Enemy`, `Ground`, `Interactable`, `UI`.
   - `Physics → Layer Collision Matrix` — отключить лишние пары (например, `Player` не сталкивается с `Interactable`).
4. **Структура папок** (порядок в проекте — залог того, что не утонете):

```
Assets/
  _Project/            ← всё своё (нижнее подчёркивание держит папку сверху)
    Art/  Models/  Textures/  Materials/
    Audio/  UI/  Animations/
    Prefabs/
    Scenes/
    Scripts/
      Core/  Player/  UI/  Data/
    Settings/          ← URP Asset, Input Actions, Volume Profiles
  ThirdParty/          ← ассеты из Asset Store
```

Правила именования: `M_` материалы, `T_` текстуры, `SM_` меши, `P_` префабы, `S_` сцены, `SFX_`/`BGM_` звуки. Скрипт — `PascalCase.cs`, имя файла = имени класса.

5. **Версионный контроль (git)**: `.gitignore` для Unity — папки `Library/`, `Temp/`, `Obj/`, `Build/`, `Builds/`, `Logs/`, `UserSettings/`, `MemoryCaptures/`, `*.csproj`, `*.sln`. Большие модели/текстуры — через **Git LFS**. `Assets/`, `Packages/manifest.json`, `ProjectSettings/` — коммитим.

---

## 3. Blender: моделирование под Unity

### Настройки сцены

`Properties → Scene → Units`: **Metric**, **Unit Scale 1.0**, Length Meters. Тогда 1 единица Blender = 1 м Unity.

### Обязательные привычки

| Привычка | Зачем |
|---|---|
| **Применять трансформы** перед экспортом: `Ctrl+A → All Transforms` (или Scale и Rotation) | Неприменённый масштаб ломает размеры, коллайдеры, физику и анимацию. |
| **Origin (точка опоры) внизу по центру** (`Object → Set Origin → Origin to 3D Cursor` при курсоре в (0,0,0)) | Объект ставится «на пол», вращается вокруг себя. |
| **Модель стоит на Z=0**, смотрит в −Y | В Unity окажется на земле и лицом в +Z. |
| **Отдельные объекты для подвижных частей** (дверь, колесо, ствол, рука) | В Unity удобно анимировать/крутить через код. |
| **Применять модификаторы** или включить `Apply Modifiers` при экспорте | Иначе в Unity уедет недоделанная геометрия. |
| **Нормали наружу** (`Alt+N → Recalculate Outside`, `Shift+N`) | Иначе модель будет «просвечивать» (backface culling). |
| **Шейд-смус корректно**: `Object → Shade Smooth` + `Shade Auto Smooth` (Blender 4.1+) | Резкие грани не должны мылиться. |

### Топология и UV (кратко)

- Для игр: **квады и треугольники**, без n-gon'ов и «каши»; плотность сетки — под размер объекта на экране.
- **Bevel** на острых углах + **Subdivision Surface** (1–2 уровня) для плавных форм; перед экспортом применить.
- **Mirror** — моделить половину; `Apply` перед экспортом.
- **UV**: `Tab → A → U → Smart UV Project` или ручные швы (`Ctrl+R`/`K` → `U → Unwrap`). UV нужны для текстур и лайтмапов. Следите, чтобы UV не накладывались друг на друга (кроме намеренных).
- Не масштабируйте объект в Edit Mode «на глаз» без применения — растянутые UV и неравномерный bevel.

### Арматура (персонажи)

1. Скелет создаётся в позе **T-pose** (руки в стороны), лицом в −Y.
2. Один **корневой** bone в (0,0,0).
3. Имена костей осмысленные (`Hips`, `Spine`, `Head`, `UpperArm.L`…).
4. Привязка: выделить меш → Shift+выделить арматуру → `Ctrl+P → With Automatic Weights`. Проверить/поправить в **Weight Paint**.
5. В Unity `Quality → Skin Weights` = 4 кости; лишние веса запекаются/отбрасываются.
6. Для **Humanoid**-анимаций (ретаргетинг на любых персонажей) важна T-pose и корректные имена/иерархия; если не уверены — используйте **Generic**.

### Анимация в Blender под Unity

- Каждый клип — отдельный **Action** с понятным именем (`Idle`, `Walk`, `Run`, `Attack`).
- В экспорте FBX: `Animation Mode → Actions` (каждый Action станет отдельным клипом в Unity).
- Анимации «на месте» (in-place) для персонажа под управлением кодом — без перемещения корня.
- Частота кадров сцены = 30 (или 24/60, но одинаково для всех клипов).

---

## 4. Материалы и текстуры

### Blender → Unity: что во что превращается

| Blender (Principled BSDF) | Unity (URP/Lit) | Примечание |
|---|---|---|
| Base Color | Base Map | цвет/альбедо, sRGB |
| Metallic | Metallic Map (канал **R**) | 0 — диэлектрик, 1 — металл |
| Roughness | **Smoothness** = `1 − Roughness` | в канал **A** карты Metallic |
| Normal | Normal Map | касательные нормали, тип **Normal map** при импорте |
| Emission | Emission | |
| Alpha | Surface Type = Transparent/Cutout | для стекла/листвы |

**Упаковка карт в Unity (Standard / URP Lit):** `MetallicMap`: **R** = Metallic, **A** = Smoothness (инвертированная Roughness). AO обычно в отдельный канал/шейдер (URP Lit — Occlusion Map, канал G).

> **HDRP** использует Mask Map: R = Metallic, G = AO, B = Detail, A = Smoothness. Не путайте пайплайны.

### Практика

- Называйте материалы `M_Имя`, текстуры `T_Имя_BaseColor`, `T_Имя_Normal`, `T_Имя_Mask`.
- **Не рассчитывайте на текстуры, вшитые в FBX** — Unity часто их игнорирует. Экспортируйте текстуры отдельными PNG/TGA рядом и назначайте вручную (или через `Extract Materials`).
- В Blender достаточно **одного материала Principled BSDF** на объект (или несколько material slots для разных частей). Сложные ноды (Mix, Noise, процедурные) **не переносятся** — запекайте в текстуры (`Bake → Diffuse/ Normal/ Roughness`).
- Процедурные материалы без текстур в Unity не появятся: FBX несёт только базовые параметры (цвет, metallic, roughness), а не граф нод.
- Для стилизации/простых игр можно обойтись цветными материалами URP/Lit без текстур — быстрее и легче.

---

## 5. Экспорт из Blender в Unity

### FBX (основной путь)

`File → Export → FBX (.fbx)` (в Blender 4.x встроен). Рекомендуемые настройки:

**Include**
- `Selected Objects` — если экспортируете только выделенное (или `Visible Objects`);
- `Object Types`: Mesh, Armature, Empty (камеры/свет — выкл.);
- `Custom Properties` — выкл.

**Transform**
- `Scale`: **1.0**, `Apply Scalings`: **All Local** (по умолчанию);
- `Apply Unit`: ✔ (если есть);
- `Forward`: **−Z Forward**, `Up`: **Y Up**;
- `Use Space Transform`: выкл., `Apply Transform`: выкл.

**Geometry**
- `Apply Modifiers`: ✔;
- `Smoothing`: **Face** (или Normals Only, если настроен auto smooth);
- `Export Normals`: ✔, `Export Tangents`: ✔;
- `Triangulate`: выкл. (Unity триангулирует сам), `Generate Lightmap UVs`: по желанию (лучше в Unity).

**Armature**
- `Primary Bone Axis`: **Y**, `Secondary Bone Axis`: **X**;
- `Add Leaf Bones`: выкл.; `Only Deform Bones`: ✔.

**Animation** (если есть)
- `Bake Animation`: ✔; `Sampling Rate`: 1;
- `Animation Mode`: **Actions**;
- `Simplify`: выкл. (или 0).

**Materials**
- `Export Materials`: ✔, `Path Mode`: **Copy**, `Embed Textures`: выкл. (текстуры кладём в Unity отдельно).

> Если модель в Unity оказалась в **100 раз меньше/больше** — проверьте `Apply Scalings` (`FBX Units Scale` / `All Local`) и `Scale Factor` на вкладке Model при импорте (`1` → `0.01` или `100`). Если **лежит на боку** — проверьте `Forward/Up` и `Bake Axis Conversion`. Всегда сверяйтесь с кубом Unity (1 м).

### Альтернатива: glTF/GLB

`File → Export → glTF 2.0` (`.glb`). В Unity — пакет **glTFast** (или UnityGLTF). Плюс: PBR-материалы и текстуры переносятся аккуратнее. Минус: нужен доп. пакет; FBX — стандарт индустрии для Unity.

### Чеклист перед экспортом

- [ ] `Ctrl+A → All Transforms` (Scale = 1, Rotation = 0).
- [ ] Origin в нужном месте (низ по центру).
- [ ] Модель смотрит в −Y, стоит на Z = 0.
- [ ] Нормали пересчитаны наружу, `Shade Smooth/Auto Smooth` настроен.
- [ ] Модификаторы применены или включён `Apply Modifiers`.
- [ ] Материалы названы, текстуры лежат отдельными файлами.
- [ ] Арматура в T-pose, веса проверены.
- [ ] Имя объекта/файла осмысленное (`SM_Barrel.fbx`).

---

## 6. Импорт в Unity

1. Перетащите `.fbx` (и текстуры) в `Assets/_Project/Art/Models` (текстуры — в `Textures`). Unity импортирует автоматически.
2. Выделите FBX → **Inspector**. Сверху вкладки: **Model | Rig | Animation | Materials**.

### Вкладка Model

| Параметр | Значение |
|---|---|
| Scale Factor | `1` (меняйте только если размер неверный) |
| Convert Units | ✔ |
| Import BlendShapes | ✔ (если есть мимика) |
| Import Cameras / Lights | выкл. |
| Normals | **Import** (если норм нет — Calculate) |
| Tangents | **Calculate** (нужно для нормал-карт) |
| Swap UVs | выкл. |
| Generate Lightmap UVs | ✔ для статичной геометрии уровней |
| Mesh Compression | Off для главных объектов, Low/Medium для массовки |
| **Generate Colliders** | ✔ для статичных уровней (повесит MeshCollider) |

### Вкладка Rig

- Статика/пропы — **Animation Type: None**.
- Анимированные пропы (дверь, механизм) — **Generic**.
- Персонажи — **Humanoid** (нужен T-pose; `Avatar Definition: Create From This Model`), для нестандартных скелетов — **Generic**.
- `Optimize`: ✔.

### Вкладка Animation

- `Import Animation`: ✔ (если есть клипы).
- В списке `Clips` для каждого: **Loop Time** ✔ для `Idle/Walk/Run`, выкл. для `Attack/Death`.
- Для анимаций «на месте» (in-place): `Root Transform Rotation` и `Position (Y)` → **Bake Into Pose** ✔.
- `Root Transform Position (XZ)` → Bake Into Pose (если корень не должен двигать персонажа).
- `Animation Compression`: `Optimal` (или `Off` для точности).

### Вкладка Materials

- `Material Creation Mode`: **Import via MaterialDescription** (или Standard);
- `Location`: **Use External Materials (Legacy)** — материалы создадутся рядом, их удобно править;
- `Naming`: By Base Texture Name; `Search Recursively`: ✔.
- Дальше: **Extract Materials…** → выбрать папку `Materials`.
- Материалы из FBX обычно получают шейдер `Standard`. Для URP: выделить → `Edit → Rendering → Materials → Convert Selected Built-in Materials to URP` (в Unity 6: `Window → Rendering → Render Pipeline Converter`), либо создать вручную `Material → Shader: Universal Render Pipeline/Lit` и назначить текстуры.
- `Rendering Layer Mask` / `Enable GPU Instancing` — ✔ для массовых объектов.

### Текстуры (Inspector текстуры)

| Карта | Texture Type | sRGB (Color Texture) |
|---|---|---|
| Base Color / Albedo | Default | ✔ |
| Normal Map | **Normal map** | — |
| Metallic/Smoothness (маска), AO | Default | ✘ |
| Emission | Default | ✔ |

- `Max Size` 1024/2048 (не 8192 «на всякий случай»), `Compression`: Normal/High, `Generate Mip Maps`: ✔ (для 3D), `Wrap Mode`: Repeat (Clamp для UI/декалей), `Aniso Level`: 4–8 для пола.
- `Read/Write` выкл. (экономит память), если не читаете пиксели из кода.

### Префаб из импортированной модели

1. Перетащите FBX из Project в сцену.
2. В Hierarchy раскройте объект, поправьте материалы/коллайдеры/скрипты (дочерние объекты — части модели).
3. Перетащите корневой объект из Hierarchy обратно в Project (в `Prefabs/`) → создастся **Prefab** (синий куб). Изменения модели-исходника потом можно применять через `Overrides → Apply All`.
4. **Не редактируйте сцену через экземпляр** — правьте префаб (кнопка `Open` / двойной клик → Prefab Mode), иначе изменения разойдутся по инстансам.

---

## 7. Префабы, коллайдеры, физика

### Префабы

- **Prefab** — шаблон; **Prefab Variant** — префаб на основе другого префаба (например, `Enemy_Orc` на базе `Enemy_Base`).
- В коде: `Instantiate(prefab, position, rotation)` — создать; `Destroy(go)` — удалить; `Instantiate(prefab, parent)` — с родителем.
- Ссылка на префаб в скрипте: `[SerializeField] private GameObject bulletPrefab;` (перетащить в Inspector).
- Вложенные префабы поддерживаются; `PrefabUtility.InstantiatePrefab` — если нужна связь с префабом в редакторе.

### Коллайдеры

| Коллайдер | Когда |
|---|---|
| `BoxCollider` / `SphereCollider` / `CapsuleCollider` | Дешёвые и стабильные — для всего, что движется. |
| `MeshCollider` (без Convex) | Только статичная геометрия уровня. |
| `MeshCollider` + **Convex** ✔ | Для динамических объектов сложной формы (максимум ~255 полигонов). |
| `CharacterController` | Игрок/NPC с «капсулой», не проваливается, не переворачивается. |

- **Триггер**: `Is Trigger` ✔ — событие `OnTriggerEnter/Stay/Exit` вместо физического столкновения. Хотя бы у одного из объектов должен быть `Rigidbody`.
- **Rigidbody**: включает физику. `Mass`, `Drag` (в Unity 6 — `Linear Damping`/`Angular Damping`), `Constraints → Freeze Rotation` для капсулы игрока, `Interpolate` для плавности, `Collision Detection → Continuous` для пуль.
- `Physics Materials` — трение (`Friction`) и упругость (`Bounciness`) на коллайдер.

### Слои и маски (Raycast, триггеры)

- Создайте слои в `Tags and Layers`, назначьте объектам.
- В коде: `LayerMask.GetMask("Ground", "Enemy")` или `[SerializeField] private LayerMask hitMask;` (в Inspector — выпадающий список).
- `Physics.Raycast(origin, direction, out hit, distance, mask)` — луч; `Physics.OverlapSphere(pos, radius, mask)` — всё в радиусе.
- `QueryTriggerInteraction.Ignore` — чтобы луч не попадал в триггеры.

---

## 8. Скрипты: с чего начать

- Скрипт создаётся в `Assets/_Project/Scripts` → `Create → C# Script`. Имя файла = имя класса (`PlayerController.cs` → `class PlayerController`).
- Чтобы скрипт работал на объекте, он должен наследоваться от **`MonoBehaviour`** и быть добавлен как компонент (`Add Component` или перетаскиванием).
- **Нельзя** создавать `MonoBehaviour` через `new` — только `AddComponent<T>()` / `GetComponent<T>()`.
- Приватные поля видны в Inspector, если пометить `[SerializeField]`:

```csharp
[Header("Движение")]
[SerializeField] private float speed = 5f;       // видно в инспекторе, но не public
[SerializeField, Range(0f, 1f)] private float volume = 0.8f;
[Tooltip("Сила прыжка в метрах")]
[SerializeField] private float jumpHeight = 1.2f;
private Rigidbody _rb;                            // скрытое поле, кэш компонента
```

- **Кэшируйте компоненты** в `Awake()` (`_rb = GetComponent<Rigidbody>();`), а не ищите их каждый кадр.
- **`RequireComponent`** автоматически добавит зависимость:

```csharp
[RequireComponent(typeof(CharacterController))]
public class PlayerController : MonoBehaviour { /* ... */ }
```

- **События** вместо прямых связей: `Health` кричит `OnHealthChanged`, UI подписывается. Так UI и логика не знают друг о друге.
- **ScriptableObject** — для данных (предметы, оружие, настройки врагов):

```csharp
[CreateAssetMenu(menuName = "Game/Item", fileName = "NewItem")]
public class ItemDefinition : ScriptableObject
{
    public string displayName;
    public Sprite icon;
    public int maxStack = 99;
}
```

- **Пространства имён** (`namespace MyGame.Player { ... }`) — чтобы не было конфликтов имён.
- **Assembly Definition** (`.asmdef`) — ускоряет компиляцию в крупных проектах; для старта не обязателен.
- **Отладка**: `Debug.Log($"HP: {hp}")`, `Debug.LogWarning`, `Debug.LogError`, `Debug.DrawRay(origin, dir * 5f, Color.red)`. `Debug.Break()` — пауза при выполнении.

Полный набор готовых скриптов — в файле **[Шпаргалка-Unity-код.md](Шпаргалка-Unity-код.md)**.

---

## 9. Управление объектами из кода

### Transform — основа всего

```csharp
transform.position = new Vector3(0, 2, 0);        // мировые координаты
transform.localPosition = Vector3.zero;            // относительно родителя
transform.rotation = Quaternion.Euler(0, 90, 0);   // мировые углы
transform.localScale = Vector3.one * 2f;
transform.Rotate(Vector3.up, 90f * Time.deltaTime);          // вращать вокруг оси
transform.Translate(Vector3.forward * 2f * Time.deltaTime);  // двигать вперёд
```

| Хочу | Как правильно |
|---|---|
| Плавно двигать | `Vector3.MoveTowards(current, target, speed * Time.deltaTime)` или `Vector3.Lerp`/`Mathf.SmoothDamp` |
| Плавно поворачивать | `Quaternion.RotateTowards(from, to, speed * dt)` или `Quaternion.Slerp` |
| Смотреть на цель | `transform.LookAt(target)` |
| Найти объект | `GameObject.Find("Name")` (только в `Awake/Start` и редко!), `GameObject.FindWithTag("Player")`, `FindFirstObjectByType<T>()` |
| Создать/удалить | `Instantiate`, `Destroy(obj, delay)` |
| Вкл/выкл объект | `gameObject.SetActive(true/false)` |
| Вкл/выкл компонент | `enabled = false` у компонента |
| Активные дочерние | `transform.childCount`, `transform.GetChild(i)` |
| Родитель | `transform.SetParent(parent, worldPositionStays: true)` |

> `Find*` каждый кадр — дорого. Находите один раз в `Awake/Start` и храните ссылку. Ссылки на сцену можно задавать через `[SerializeField]` в инспекторе.

### Время

- `Time.deltaTime` — секунды с прошлого кадра (для `Update`).
- `Time.fixedDeltaTime` — шаг физики (для `FixedUpdate`).
- `Time.timeScale = 0f` — пауза (не забывайте, что `Time.deltaTime` станет 0; UI-анимации на `unscaledTime`).
- `Time.time` — время с начала игры (удобно для кулдаунов).

### Движение: Rigidbody или CharacterController?

| | **Rigidbody** | **CharacterController** |
|---|---|---|
| Физика | Полноценная (толкается, падает, отскоки) | Кинематический «капсульный» контроллер |
| Как двигать | `MovePosition`, `velocity`/`linearVelocity`, `AddForce` — **в FixedUpdate** | `Move(direction * speed * Time.deltaTime)` — в `Update` |
| Прыжок | `AddForce(Vector3.up * force, ForceMode.Impulse)` | вручную через `velocity.y = sqrt(h * -2g)` |
| Лестницы/склоны | Нужны настройки | `Slope Limit`, `Step Offset` из коробки |
| Кому | Ящики, бочки, пули, обломки, простые персонажи | Игрок от 3-го/1-го лица |

- `MovePosition` в `Update` вызывает дрожание — только `FixedUpdate`.
- Не меняйте `transform.position` у объекта с `Rigidbody` каждый кадр — физика будет «спорить» с вами (телепорт — можно, но лучше `Rigidbody.position` + `MovePosition`).
- `Rigidbody.velocity` в Unity 6 переименован в **`linearVelocity`** (старое свойство помечено устаревшим).

### Физика: события

```csharp
private void OnCollisionEnter(Collision collision) { /* столкновение */ }
private void OnTriggerEnter(Collider other)        { /* вход в триггер */ }
private void OnTriggerStay(Collider other)         { /* внутри триггера каждый FixedUpdate */ }
private void OnTriggerExit(Collider other)         { /* выход */ }
```

Проверка «кто это»: `other.CompareTag("Player")`, `other.TryGetComponent(out PlayerController player)`, `other.gameObject.layer == LayerMask.NameToLayer("Enemy")`.

### Камера

- **Cinemachine** (пакет): `CinemachineCamera` + `CinemachineFollow`/`CinemachineRotationComposer`, цель — игрок. Так делается 90% камер (слежение, орбита, коллизии).
- Вручную: в `LateUpdate` ставьте камеру относительно цели (`target.position - rotation * Vector3.forward * distance`) — см. пример в шпаргалке.
- `Camera.main` — камера с тегом `MainCamera`. Кэшируйте её.

---

## 10. Ввод: новое и старое

### Input System (новый, рекомендуемый)

1. Установите пакет `Input System`, включите `Active Input Handling = Input System Package (New)` (или `Both`).
2. `Create → Input Actions` → ассет `PlayerControls` в `Assets/_Project/Settings`.
3. Создайте **Action Map** `Player` и действия:

| Action | Type | Привязки |
|---|---|---|
| `Move` | Value, **Vector2** | 2D Vector (WASD / стрелки / левый стик) |
| `Look` | Value, Vector2 | Delta: Mouse Delta; правый стик |
| `Jump` | Button | Space; геймпад A |
| `Sprint` | Button | Left Shift |
| `Fire` | Button | Left Mouse Button |
| `Interact` | Button | E |
| `Pause` | Button | Escape |

4. `Save Asset` → `Generate C# Class` (по желанию) или на объект игрока добавьте **`PlayerInput`**:
   - `Actions` = `PlayerControls`;
   - `Default Map` = `Player`;
   - `Behaviour` = **Send Messages**: Unity будет вызывать на компонентах объектах методы `OnMove(InputAction.CallbackContext)`, `OnJump(...)` и т.д. (должны быть `public` и с точно таким именем `On<Action>`).
   - Либо `Invoke Unity Events` / `Invoke C# Events` — если хотите привязывать вручную.
5. Пример обработчика:

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class InputExample : MonoBehaviour
{
    private Vector2 _move;

    // Имя = "On" + имя Action из Input Actions
    public void OnMove(InputAction.CallbackContext ctx) => _move = ctx.ReadValue<Vector2>();
    public void OnJump(InputAction.CallbackContext ctx)
    {
        if (ctx.performed) Debug.Log("Прыжок!");
    }

    private void Update()
    {
        // _move.x — влево/вправо, _move.y — вперёд/назад
    }
}
```

> Без `PlayerInput` можно и вручную: `InputAction moveAction;` + `moveAction.Enable()` и `moveAction.ReadValue<Vector2>()`. Но компонент `PlayerInput` с `Send Messages` — самый быстрый старт.

### Старый Input Manager (если включён `Both`)

```csharp
float h = Input.GetAxis("Horizontal");      // A/D, стрелки
float v = Input.GetAxis("Vertical");        // W/S
if (Input.GetButtonDown("Jump")) { }        // Space
if (Input.GetMouseButtonDown(0)) { }        // ЛКМ
float x = Input.GetAxis("Mouse X");         // движение мыши
// или напрямую по клавишам:
if (Input.GetKeyDown(KeyCode.E)) { }
```

Минусы старого ввода: сложно с геймпадами, нет ремапа «из коробки», нет поддержки новых устройств. Для нового проекта — Input System.

---

## 11. UI

В Unity два подхода. **uGUI (Canvas)** — быстрее для классических меню/HP-баров, огромная база примеров. **UI Toolkit** — современный (UXML + USS, похож на HTML/CSS), удобен для сложных редакторских и runtime-интерфейсов.

### uGUI (Canvas)

Иерархия: `Canvas` → `Panel / Image / Text (TMP) / Button / Slider`.

1. `Create → UI → Canvas`. В `Canvas`:
   - `Render Mode`: **Screen Space - Overlay** (поверх всего) / `Screen Space - Camera` / `World Space` (UI в 3D-мире, например, HP-бар над врагом).
   - **`CanvasScaler`**: `UI Scale Mode = Scale With Screen Size`, `Reference Resolution = 1920×1080`, `Match = 0.5` — одинаково выглядит на разных экранах.
2. **EventSystem** создаётся автоматически (нужен для кликов/наведения; без него кнопки не работают!).
3. **RectTransform** (у любого UI-элемента):
   - **Anchors** (якоря) — к какой точке/стороне родителя привязан элемент. `Alt+Shift` + клик по пресету — сразу выставить anchor и pivot.
   - `Left/Top/Right/Bottom` — отступы; `Pos X/Y`, `Width/Height`.
   - Растянуть на весь экран: anchor preset `Stretch/Stretch`, offsets = 0.
4. **Текст** — только **TextMeshPro** (`UI → Text - TextMeshPro`). При первом создании появится окно `Import TMP Essentials` → Import.
5. **Кнопка**: `Button` + дочерний `Text (TMP)`. События:
   - в Inspector: `On Click ()` → `+` → перетащить объект → выбрать метод (например, `GameManager.StartGame()`);
   - или из кода: `button.onClick.AddListener(StartGame);`.
6. **Картинки**: `Image` (`Image Type = Filled`, `Fill Method = Horizontal` — для полоски HP; `fillAmount` 0..1), `Raw Image` (видео/текстуры без спрайта).
7. **Layout**: `Horizontal/Vertical Layout Group`, `Grid Layout Group`, `Content Size Fitter` — авто-раскладка списков и меню.
8. `Canvas Group` — прозрачность (`alpha`) и `interactable`/`blocksRaycasts` для целых панелей (удобно для показа/скрытия меню).

Пример скрипта UI — в шпаргалке (`HealthBarUI`, `MainMenuUI`).

### UI Toolkit (runtime)

- `Create → UI Toolkit → UI Document` (UXML) + `Panel Settings` + стили USS.
- На объект сцены: компонент `UIDocument` (`Source Asset` = UXML, `Panel Settings`).
- В UXML: `<ui:Button name="play-button" text="Играть" />`.
- В коде:

```csharp
using UnityEngine;
using UnityEngine.UIElements;

public class MainMenu : MonoBehaviour
{
    [SerializeField] private UIDocument document;

    private void OnEnable()
    {
        var root = document.rootVisualElement;
        root.Q<Button>("play-button").clicked += OnPlay;
    }

    private void OnDisable()
    {
        document.rootVisualElement.Q<Button>("play-button").clicked -= OnPlay;
    }

    private void OnPlay() => Debug.Log("Старт игры");
}
```

- Стили — через USS (аналог CSS): `.menu { flex-direction: column; align-items: center; }`.
- Плюсы: гибкая вёрстка, верстка кодом/UXML, единый стиль с редактором. Минус: меньше готовых примеров, чем у uGUI.

### Связь UI и логики

Правильный шаблон: **логика не знает про UI**, UI слушает события.

```
Health (логика) --событие OnHealthChanged--> HealthBarUI (подписан) --меняет--> Image.fillAmount / TMP_Text
```

Так можно менять UI (например, сделать мирской HP-бар над врагом), не трогая логику.

---

## 12. Звук, эффекты, свет, анимация

### Звук

- `AudioSource` на объекте + `AudioClip` в `AudioClip` поле; `Play()` / `PlayOneShot(clip)`.
- 2D/3D: у 3D-источника `Spatial Blend = 1`, `Min/Max Distance`, `Rolloff`.
- Музыка/UI — на объекте с `AudioListener` (обычно камера) или 2D-источнике.
- `AudioMixer` (Create → Audio Mixer) — группы Master/Music/SFX и громкость через `SetFloat("MusicVolume", value)`.
- Не создавайте `AudioSource` каждый выстрел — `PlayOneShot` на одном источнике.

### Particle System

- `Create → Effects → Particle System`. Основное: `Duration/Looping`, `Start Speed/Size/Lifetime/Color`, `Emission → Rate over Time/Bursts`, `Shape`, `Renderer → Material` (URP Particles/Unlit), `Color over Lifetime`, `Size over Lifetime`.
- Взрыв/попадание — `Play()` / `Stop()`; `Destroy` частиц через `Stop Action = Destroy` (или пул).

### Свет и постобработка (URP)

- `Directional Light` — солнце; `Point/Spot Light` — лампы; `Lightmap` (запекание) для статики (объекты с `Static` ✔, `Window → Rendering → Lighting`).
- **Post-processing**: `Global Volume` → `Add Override` (Bloom, Color Adjustments, Tonemapping, Vignette, Depth of Field). Профиль Volume создаётся в Project. Убедитесь, что камера использует `Post Processing` ✔ (в URP включено по умолчанию).
- `Reflection Probe` — отражения; `Light Probe Group` — свет на динамических объектах.

### Анимация

- **Animator** (Mecanim): `Animation Controller` — стейт-машина (`Animator` компонент).
  - Создать: `Create → Animation Controller`; окно `Animator` → `Create New Clip` / перетащить готовые клипы → `Parameters` (int/float/bool/trigger).
  - Переходы: `Make Transition`, условия (`Speed > 0.1`), `Has Exit Time` выкл. для отзывчивых переходов.
  - Из кода: `_animator.SetFloat("Speed", speed);` `_animator.SetBool("IsGrounded", true);` `_animator.SetTrigger("Jump");` `_animator.CrossFade("Attack", 0.1f);` Кэшируйте ID: `Animator.StringToHash("Speed")`.
- **Animation** (простой клип) — `Play()` / `Prewarm`. Для катсцен — `PlayableDirector` / `Timeline`.
- **Tweening** (плавные движения из кода): пакет **DOTween** (Asset Store) или ручной `Lerp` в корутине; для UI — `LeanTween`/`PrimeTween`.

---

## 13. Оптимизация

Порядок действий: **сначала измерьте** (Profiler, Frame Debugger, Stats), потом оптимизируйте. Не оптимизируйте вслепую.

| Проблема | Решение |
|---|---|
| Много draw call | Статичные объекты → `Static` ✔ (Static Batching); общие материалы/атласы; `GPU Instancing` ✔; URP — **SRP Batcher** (один шейдер/пасс); `LOD Group`; `Occlusion Culling` (`Window → Rendering → Occlusion Culling`). |
| Тяжёлый CPU | Кэшируйте `GetComponent`/`Find`; не вызывайте LINQ, `string`-конкатенацию, `new` в `Update`; используйте `CompareTag` (не `tag ==`); меньше `Instantiate/Destroy` — **пул объектов**; физика — реже (`Fixed Timestep 0.02`, не 0.005), матрица коллизий. |
| Тяжёлый GPU | Меньше realtime-теней/ламп, `Shadow Distance`, texture size 1024–2048, компрессия текстур, `MSAA` 2x, пост-обработка (Bloom дорогой), меньше прозрачных материалов/овердрав. |
| Память | `Read/Write` текстур выкл., `Mesh Compression`, `AssetBundle/Addressables` для больших ассетов, `Resources.UnloadUnusedAssets`, не держите гигантские списки в памяти. |
| Физика | Простые коллайдеры (`Box/Sphere/Capsule`), `MeshCollider` только на статике, `Rigidbody` `Sleep Threshold`, `Continuous` только для быстрых объектов, `Physics.OverlapSphere` вместо сотен `Raycast`. |
| Мобилки | URP Forward/Deferred, `Mobile` качество, без HDR/тяжёлых эффектов, IL2CPP, `ARM64`, `Managed Stripping Level = Medium`, пул всего. |

---

## 14. Сборка билда

1. `File → Build Settings` (`Ctrl+Shift+B`): `Scenes In Build` — перетащить нужные сцены в правильном порядке (стартовая — 0).
2. Выбрать платформу (Windows/Mac/Linux/Android/iOS/WebGL) → `Switch Platform` (переключает долго).
3. `Player Settings`:
   - `Company Name`, `Product Name`, `Version`;
   - `Resolution` (Fullscreen/Windowed, Supported Aspect Ratios);
   - `Color Space`: **Linear** (URP);
   - `Scripting Backend`: **IL2CPP** (для релиза/мобилок, дольше собирает), `Api Compatibility Level`: .NET Standard 2.1;
   - `Managed Stripping Level`: Medium/High + `link.xml` если рефлексия;
   - `Graphics APIs`: для Windows — Direct3D11/12; для WebGL — WebGL2.
4. `Build` (или `Build And Run`). Для отладки: `Development Build` ✔ + `Autoconnect Profiler` ✔.
5. Сохранённый `.exe` + папка `<Product>_Data` — кладите рядом всей папкой билда.

---

## 15. Типовые ошибки и решения

| Симптом | Причина | Решение |
|---|---|---|
| **Розовые/фиолетовые материалы** | Шейдер не из текущего пайплайна (Standard из Built-in в URP) | Конвертировать материалы в URP (`Edit → Rendering → Materials → Convert…` / Render Pipeline Converter) или назначить `Universal Render Pipeline/Lit`. |
| **Модель крошечная / огромная** | Масштаб в Blender, `Apply Scalings`, `Scale Factor` | `Ctrl+A → All Transforms` в Blender; на вкладке Model `Scale Factor` 1 / 0.01 / 100; сверяйтесь с кубом 1 м. |
| **Модель лежит на боку / смотрит назад** | Оси экспорта | FBX: `Forward −Z`, `Up Y`; персонаж в Blender смотрит в −Y. |
| **Модель не видно / «дырявая»** | Инвертированы нормали, backface culling | В Blender `Shift+N` (Recalculate Outside); проверить `Normals = Import`. |
| **Материал серый/белый без текстур** | Текстуры не назначены / не в проекте / сбит sRGB | Назначить карты в материале; Normal — Texture Type `Normal map`, маски — sRGB ✘. |
| **Модель без анимации** | Rig = None или не создан Avatar/клипы | Вкладка Rig: Generic/Humanoid; Animation: Import Animation ✔. |
| **Клип дёргается / едет корень** | Root Motion | Для in-place: `Bake Into Pose` для Rotation и Position (Y). |
| **Персонаж проваливается сквозь пол** | Нет коллайдера/слишком тонкий, `Rigidbody` без `Collider`, старт внутри геометрии | Добавить коллайдер, пол — с коллайдером; `CharacterController` стартует над землёй. |
| **`Missing (Mono Script)`** | Скрипт удалён/переименован, имя класса ≠ файла, ошибки компиляции | Исправить Console; имя класса = имя файла; перепривязать компонент. |
| **`NullReferenceException`** | Ссылка не назначена / объект не найден / порядок инициализации | Проверить `[SerializeField]` поля в Inspector; `Awake` для кэша, `Start` для использования; `TryGetComponent`. |
| **Кнопка не нажимается** | Нет `EventSystem` или `GraphicRaycaster`, перекрыта `CanvasGroup`/другим объектом | Добавить EventSystem; проверить `blocksRaycasts`; `Interactable` ✔. |
| **UI не масштабируется** | Нет `CanvasScaler` / неверные anchors | `Scale With Screen Size`, 1920×1080, Match 0.5; anchors под экран. |
| **Объект дрожит/дёргается** | Движение `Rigidbody` в `Update`, нет интерполяции | Двигать в `FixedUpdate` (`MovePosition`/`linearVelocity`), `Interpolate`. |
| **`Rigidbody.velocity` подчёркнут/устарел** | Unity 6 | Использовать `linearVelocity` (и `linearDamping`). |
| **Скрипт не виден в Add Component** | Ошибка компиляции, класс не `MonoBehaviour`, имя класса ≠ имя файла | Смотреть Console, исправить. |
| **Текстуры мыльные вблизи** | Маленький размер/сжатие/MipMaps | `Max Size 2048`, `Aniso Level 8`, проверить импорт. |
| **В билде нет сцены / чёрный экран** | Сцена не добавлена в Build Settings | `Build Settings → Scenes In Build`. |
| **В редакторе работает, в билде нет** | `#if UNITY_EDITOR`, пути к файлам вне `Resources`/`StreamingAssets`, рефлексия подстрижена | Не использовать `UnityEditor` в билде; `Application.persistentDataPath`/`StreamingAssets`; `link.xml`. |

---

## 16. Горячие клавиши

### Unity

| Клавиши | Действие |
|---|---|
| `Q / W / E / R / T / Y` | View / Move / Rotate / Scale / Rect / Transform |
| `F` | Сфокусировать Scene на выделенном (Frame Selected) |
| `Ctrl+P` | Play / Stop |
| `Ctrl+Shift+P` | Pause |
| `Ctrl+Alt+P` | Шаг кадра |
| `Ctrl+D` | Дублировать объект |
| `Ctrl+Shift+F` | Выровнять объект по взгляду сцены (Align With View) |
| `Ctrl+Shift+N` | Новый пустой GameObject |
| `Ctrl+Shift+C` | Открыть Console |
| `Ctrl+Shift+B` | Build Settings |
| `Ctrl+Z / Ctrl+Y` | Undo / Redo (работает и в Play, но пропадёт после Stop) |
| `V` (удерживать) | Привязка к вершине коллайдера/меша |
| `Ctrl+клик` по объекту в Scene | Выделить по имени в Hierarchy |
| `Ctrl+S` / `Ctrl+Shift+S` | Сохранить сцену / Сохранить как |

### Blender (4.x)

| Клавиши | Действие |
|---|---|
| `G / R / S` | Move / Rotate / Scale (потом X/Y/Z — по оси; `Shift+Z` — плоскость) |
| `Shift+A` | Add (добавить объект) |
| `X` / `Delete` | Удалить |
| `Tab` | Object ↔ Edit Mode |
| `Ctrl+Tab` | Object ↔ Pose Mode (для арматуры) |
| `1 / 2 / 3` | Vertex / Edge / Face |
| `E` | Extrude |
| `I` | Inset |
| `Ctrl+R` | Loop Cut (колесо — количество) |
| `K` | Knife |
| `Alt+Click` | Выделить петлю (Loop) |
| `Ctrl+B` | Bevel |
| `Ctrl+1 / 2 / 3` | Subdivision Surface |
| `Shift+N` | Пересчитать нормали наружу |
| `Ctrl+A` | Apply (Scale/Rotation/All Transforms) |
| `P` | Separate (отделить выделенное в объект) |
| `Ctrl+J` | Join (объединить объекты) |
| `F2` | Переименовать |
| `Numpad 1 / 3 / 7` | Front / Right / Top; `5` — перспектива/орто |
| `Numpad .` | Сфокусировать на выделенном |
| `Z` | Pie-меню затенения (Wireframe / Solid / Material / Rendered) |
| `Alt+Z` | X-Ray (видеть сквозь) |
| `Shift+C` (или `Home`) | Показать всю сцену |
| `Ctrl+S` / `Ctrl+Shift+S` | Save / Save As |
| `Ctrl+P` | Play анимации (в окне 3D-вида) |

---

## 17. Сквозной пример: «бочка» от Blender до выстрела

**Blender**
1. `Add → Mesh → Cylinder` (радиус 0.4, высота 1.0), `S` → 1, поставить на Z = 0 (Origin внизу: `Object → Set Origin → Origin to 3D Cursor` при курсоре в 0,0,0).
2. `Tab → Ctrl+B` — фаска 0.02; `A → Shift+N`; `Object → Shade Auto Smooth`.
3. Материал `M_Barrel`: Base Color коричневый, Metallic 0.6, Roughness 0.4. (Дерево/металл — на вкус.)
4. `Ctrl+A → All Transforms`. `File → Export → FBX`: Selected Objects, `-Z Forward`, `Y Up`, Apply Modifiers, Scale 1.0 → `SM_Barrel.fbx`.

**Unity**
5. Перетащить `SM_Barrel.fbx` в `Art/Models`, выделить → `Scale Factor 1`, `Normals: Import`, `Tangents: Calculate`. Материал конвертировать в URP/Lit (или создать свой).
6. Перетащить в сцену, поставить на землю (BoxCollider пола), добавить **`BoxCollider`/`CapsuleCollider`**, **`Rigidbody`** (Mass 20, Interpolate), скрипт `Health` (100 HP), слой `Shootable`.
7. Перетащить в `Prefabs/P_Barrel`. Удалить со сцены, расставить несколько экземпляров.
8. На камеру/игрока: скрипт `PlayerShoot` (см. шпаргалку), `LayerMask = Shootable + Ground`. `PlayerInput` с действием `Fire` (ЛКМ), `Behaviour = Send Messages`.
9. Canvas: `TMP_Text` «Очков: 0» + скрипт-счётчик, подписанный на событие `Health.Died` (или `OnDestroy`). 
10. Play: ЛКМ → луч → `Health.TakeDamage(25)` → при 0 HP `Destroy` → счётчик +1. Всё, базовый геймплей собран.

Дальше — по шпаргалке: контроллер игрока, камера, инвентарь, сохранения, пул пуль.
