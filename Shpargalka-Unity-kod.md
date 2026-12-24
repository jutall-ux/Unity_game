# Шпаргалка: код Unity (C#)

> Готовые скрипты для копирования. Все примеры рассчитаны на **Input System** (`using UnityEngine.InputSystem;`) и компонент **`PlayerInput`** с `Behaviour = Send Messages` (методы `OnMove`, `OnJump`… вызываются автоматически).
> Различия версий: **Unity 6** — `Rigidbody.linearVelocity`, `linearDamping`; **Unity 2022.3** — `Rigidbody.velocity`, `drag`.
> Как всё это связано с Blender и настройками импорта — см. [Памятка-Unity-Blender.md](Памятка-Unity-Blender.md).

## Оглавление

1. [Каркас скрипта и жизненный цикл](#1-каркас-скрипта-и-жизненный-цикл)
2. [Ссылки, атрибуты, кэширование](#2-ссылки-атрибуты-кэширование)
3. [Ввод: Input Actions](#3-ввод-input-actions)
4. [PlayerController (CharacterController)](#4-playercontroller-charactercontroller)
5. [RigidbodyMover (физический игрок)](#5-rigidbodymover-физический-игрок)
6. [OrbitCamera (камера от 3-го лица)](#6-orbitcamera-камера-от-3-го-лица)
7. [Health + события](#7-health--события)
8. [Взаимодействие: IInteractable + PlayerInteractor](#8-взаимодействие-iinteractable--playerinteractor)
9. [Стрельба: PlayerShoot](#9-стрельба-playershoot)
10. [UI: полоска HP, меню, пауза](#10-ui-полоска-hp-меню-пауза)
11. [UI Toolkit: меню на UXML](#11-ui-toolkit-меню-на-uxml)
12. [Данные: ItemDefinition + Inventory](#12-данные-itemdefinition--inventory)
13. [GameManager (синглтон) и счёт](#13-gamemanager-синглтон-и-счёт)
14. [Сохранение и загрузка (JSON)](#14-сохранение-и-загрузка-json)
15. [Пул объектов](#15-пул-объектов)
16. [Триггеры и зоны урона](#16-триггеры-и-зоны-урона)
17. [EnemyChase (NavMesh) и простой FSM](#17-enemychase-navmesh-и-простой-fsm)
18. [Animator из кода](#18-animator-из-кода)
19. [Корутины, кулдаун, таймеры](#19-корутины-кулдаун-таймеры)
20. [Мелкие полезные сниппеты](#20-мелкие-полезные-сниппеты)

---

## 1. Каркас скрипта и жизненный цикл

```csharp
using UnityEngine;

public class MyScript : MonoBehaviour
{
    private void Awake()    { /* объект создан; кэшируем свои компоненты и ссылки. Вызывается даже если компонент выключен */ }
    private void OnEnable() { /* компонент/объект включён; подписки на события */ }
    private void Start()    { /* первый кадр перед Update; используем чужие Awake-результаты */ }
    private void FixedUpdate() { /* шаг физики (по умолчанию 0.02 с). Rigidbody, MovePosition, AddForce */ }
    private void Update()   { /* каждый кадр. Ввод, таймеры, логика, движение CharacterController */ }
    private void LateUpdate() { /* после Update. Камера, следование за игроком */ }
    private void OnDisable()  { /* компонент выключен; отписки от событий */ }
    private void OnDestroy()  { /* объект уничтожен; финальная очистка */ }
}
```

| Метод | Когда | Для чего |
|---|---|---|
| `Awake` | при создании объекта, до `Start` | `GetComponent`, инициализация полей |
| `OnEnable` / `OnDisable` | при вкл/выкл (в т.ч. при `SetActive`) | подписка/отписка на события |
| `Start` | перед первым `Update` | логика, зависящая от других объектов |
| `FixedUpdate` | с шагом физики | `Rigidbody`, `CharacterController` тоже можно, но обычно в `Update` |
| `Update` | раз в кадр | ввод, таймеры, `Time.deltaTime` |
| `LateUpdate` | после всех `Update` | камера, порядок отрисовки |
| `OnTriggerEnter/Stay/Exit` | физика | триггеры |
| `OnCollisionEnter/Stay/Exit` | физика | столкновения |
| `OnValidate` | при изменении в Inspector | проверка/подтяжка значений в редакторе |
| `Reset` | при добавлении компонента/Reset в Inspector | значения по умолчанию |

> Порядок `Awake` между разными объектами не гарантирован. Если нужно строго — `Project Settings → Script Execution Order` или инициализация в `Start`.

---

## 2. Ссылки, атрибуты, кэширование

```csharp
using UnityEngine;

[RequireComponent(typeof(Rigidbody))]
public class ExampleRefs : MonoBehaviour
{
    [Header("Настройки")]
    [SerializeField] private float speed = 5f;
    [SerializeField, Range(0f, 1f)] private float volume = 0.8f;
    [SerializeField, Min(0f)] private float radius = 1f;
    [Tooltip("Цель, за которой следуем")]
    [SerializeField] private Transform target;
    [SerializeField] private GameObject bulletPrefab;
    [SerializeField] private LayerMask groundMask;

    private Rigidbody _rb;
    private Collider _col;

    private void Awake()
    {
        _rb = GetComponent<Rigidbody>();
        _col = GetComponent<Collider>();

        if (target == null) target = GameObject.FindWithTag("Player")?.transform;
        if (!TryGetComponent(out Animator animator)) Debug.LogWarning("Нет Animator", this);
    }
}
```

- `GetComponent<T>()` — компонент на этом объекте; `GetComponentInParent<T>()` / `GetComponentInChildren<T>()` / `GetComponents<T>()`.
- `TryGetComponent(out T c)` — безопасный вариант без `NullReferenceException`.
- Создание/удаление из кода:

```csharp
GameObject go = Instantiate(bulletPrefab, transform.position, transform.rotation);
go.transform.SetParent(transform, true);
go.GetComponent<Rigidbody>().AddForce(transform.forward * 10f, ForceMode.Impulse);
// или добавить компонент на лету:
var rb = go.AddComponent<Rigidbody>();
rb.mass = 2f;

Destroy(go);            // в конце кадра
Destroy(go, 3f);        // через 3 секунды
```

- `CompareTag("Player")` быстрее, чем `gameObject.tag == "Player"`.

---

## 3. Ввод: Input Actions

**Ассет `PlayerControls`** (Create → Input Actions), Action Map `Player`:

| Action | Type | Control |
|---|---|---|
| `Move` | Value / Vector2 | 2D Vector: WASD / стрелки / левый стик |
| `Look` | Value / Vector2 (или Delta) | Mouse Delta / правый стик |
| `Jump` | Button | Space / геймпад A |
| `Sprint` | Button | Left Shift |
| `Fire` | Button | Left Mouse Button |
| `Interact` | Button | E |
| `Pause` | Button | Escape |

### Вариант A: `PlayerInput` + Send Messages (используется в примерах ниже)

На объекте игрока компонент `PlayerInput`: `Actions = PlayerControls`, `Default Map = Player`, `Behaviour = Send Messages`. Unity сама вызовет публичные методы `On<Action>(InputAction.CallbackContext ctx)` на этом же GameObject.

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class InputHandler : MonoBehaviour
{
    private Vector2 _move;

    public void OnMove(InputAction.CallbackContext ctx) => _move = ctx.ReadValue<Vector2>();
    public void OnJump(InputAction.CallbackContext ctx) { if (ctx.performed) Debug.Log("Jump"); }
    public void OnFire(InputAction.CallbackContext ctx) { if (ctx.performed) Debug.Log("Fire"); }
}
```

Фазы `ctx`: `started` (нажатие/начало), `performed` (сработало), `canceled` (отпустили). Для кнопок обычно проверяют `ctx.performed`.

### Вариант B: вручную через InputActionAsset

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class ManualInput : MonoBehaviour
{
    [SerializeField] private InputActionAsset actions; // перетащить PlayerControls
    private InputAction _move;
    private InputAction _jump;

    private void OnEnable()
    {
        var map = actions.FindActionMap("Player", throwIfNotFound: true);
        _move = map.FindAction("Move", throwIfNotFound: true);
        _jump = map.FindAction("Jump", throwIfNotFound: true);
        _jump.performed += OnJump;
        map.Enable();
    }

    private void OnDisable()
    {
        _jump.performed -= OnJump;
        actions.FindActionMap("Player").Disable();
    }

    private void OnJump(InputAction.CallbackContext ctx) => Debug.Log("Jump");

    private void Update()
    {
        Vector2 v = _move.ReadValue<Vector2>();
    }
}
```

### Вариант C: сгенерированный C#-класс

В ассете `PlayerControls` включить `Generate C# Class` → `Apply`. Тогда:

```csharp
private PlayerControls _controls;

private void Awake()
{
    _controls = new PlayerControls();
    _controls.Player.Jump.performed += ctx => Debug.Log("Jump");
}

private void OnEnable()  => _controls.Player.Enable();
private void OnDisable() => _controls.Player.Disable();

private void Update()
{
    Vector2 move = _controls.Player.Move.ReadValue<Vector2>();
}
```

### Старый Input Manager (если `Active Input Handling = Both`)

```csharp
float h = Input.GetAxis("Horizontal");
float v = Input.GetAxis("Vertical");
if (Input.GetButtonDown("Jump")) { /* ... */ }
if (Input.GetMouseButtonDown(0)) { /* ... */ }
if (Input.GetKeyDown(KeyCode.E)) { /* ... */ }
```

---

## 4. PlayerController (CharacterController)

Ходит относительно камеры, бегает, прыгает, вращается в сторону движения, кормит Animator (`Speed`, `IsGrounded`).

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

[RequireComponent(typeof(CharacterController))]
public class PlayerController : MonoBehaviour
{
    [Header("Движение")]
    [SerializeField] private float walkSpeed = 4.5f;
    [SerializeField] private float sprintSpeed = 7f;
    [SerializeField] private float rotationSpeed = 12f;

    [Header("Прыжок и гравитация")]
    [SerializeField] private float jumpHeight = 1.2f;
    [SerializeField] private float gravity = -20f;

    [Header("Ссылки")]
    [SerializeField] private Transform cameraTransform;
    [SerializeField] private Animator animator;

    private CharacterController _cc;
    private Vector2 _moveInput;
    private bool _sprintHeld;
    private float _verticalVelocity;

    private static readonly int SpeedId = Animator.StringToHash("Speed");
    private static readonly int GroundedId = Animator.StringToHash("IsGrounded");

    private void Awake()
    {
        _cc = GetComponent<CharacterController>();
        if (cameraTransform == null && Camera.main != null)
            cameraTransform = Camera.main.transform;
    }

    // --- PlayerInput (Send Messages) ---
    public void OnMove(InputAction.CallbackContext ctx) => _moveInput = ctx.ReadValue<Vector2>();
    public void OnSprint(InputAction.CallbackContext ctx) => _sprintHeld = ctx.ReadValueAsButton();

    public void OnJump(InputAction.CallbackContext ctx)
    {
        if (ctx.performed && _cc.isGrounded)
            _verticalVelocity = Mathf.Sqrt(jumpHeight * -2f * gravity);
    }

    private void Update()
    {
        // Направление относительно камеры (по полу)
        Vector3 forward = cameraTransform ? cameraTransform.forward : transform.forward;
        Vector3 right = cameraTransform ? cameraTransform.right : transform.right;
        forward.y = 0f;
        right.y = 0f;
        forward.Normalize();
        right.Normalize();

        Vector3 moveDir = forward * _moveInput.y + right * _moveInput.x;
        if (moveDir.sqrMagnitude > 1f) moveDir.Normalize();

        float speed = _sprintHeld ? sprintSpeed : walkSpeed;
        _cc.Move(moveDir * (speed * Time.deltaTime));

        // Поворот в сторону движения
        if (moveDir.sqrMagnitude > 0.001f)
        {
            Quaternion targetRotation = Quaternion.LookRotation(moveDir);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation,
                                                  rotationSpeed * Time.deltaTime);
        }

        // Гравитация и прилипание к земле
        if (_cc.isGrounded && _verticalVelocity < 0f)
            _verticalVelocity = -2f;

        _verticalVelocity += gravity * Time.deltaTime;
        _cc.Move(Vector3.up * (_verticalVelocity * Time.deltaTime));

        // Анимации
        if (animator)
        {
            Vector3 planar = new Vector3(_cc.velocity.x, 0f, _cc.velocity.z);
            animator.SetFloat(SpeedId, planar.magnitude, 0.1f, Time.deltaTime);
            animator.SetBool(GroundedId, _cc.isGrounded);
        }
    }
}
```

**Настройка в сцене:** на игроке `CharacterController` (Height 2, Radius 0.4, Center (0,1,0), Step Offset 0.3, Slope Limit 45), на нём же `PlayerInput` (Actions `PlayerControls`, Behaviour `Send Messages`), `Animator` с параметрами `Speed` (Float) и `IsGrounded` (Bool). Камера — дочерний объект или отдельная `OrbitCamera`, ссылка `cameraTransform` на неё.

> Если в проекте только `CharacterController` без `Rigidbody`, триггеры на игроке всё равно сработают (у CharacterController есть встроенный «кинематический» Rigidbody-подобный механизм). Для `OnCollisionEnter` нужен хотя бы один `Rigidbody` на паре.

---

## 5. RigidbodyMover (физический игрок)

Для бочек, ящиков и «физических» персонажей. Движение — только в `FixedUpdate`.

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

[RequireComponent(typeof(Rigidbody))]
public class RigidbodyMover : MonoBehaviour
{
    [SerializeField] private float speed = 6f;
    [SerializeField] private float jumpForce = 6f;
    [SerializeField] private Transform cameraTransform;
    [SerializeField] private LayerMask groundMask = ~0;
    [SerializeField] private float groundCheckRadius = 0.25f;
    [SerializeField] private float groundCheckOffset = 0.95f;

    private Rigidbody _rb;
    private Vector2 _input;
    private bool _jumpRequested;

    private void Awake()
    {
        _rb = GetComponent<Rigidbody>();
        if (!cameraTransform && Camera.main) cameraTransform = Camera.main.transform;
    }

    public void OnMove(InputAction.CallbackContext ctx) => _input = ctx.ReadValue<Vector2>();
    public void OnJump(InputAction.CallbackContext ctx) { if (ctx.performed) _jumpRequested = true; }

    private bool IsGrounded()
    {
        Vector3 feet = transform.position + Vector3.down * groundCheckOffset;
        return Physics.CheckSphere(feet, groundCheckRadius, groundMask, QueryTriggerInteraction.Ignore);
    }

    private void FixedUpdate()
    {
        Vector3 forward = cameraTransform ? cameraTransform.forward : Vector3.forward;
        Vector3 right = cameraTransform ? cameraTransform.right : Vector3.right;
        forward.y = 0f;
        right.y = 0f;
        forward.Normalize();
        right.Normalize();

        Vector3 dir = forward * _input.y + right * _input.x;
        if (dir.sqrMagnitude > 1f) dir.Normalize();

        // Unity 2022.3: заменить linearVelocity на velocity
        Vector3 velocity = dir * speed;
        velocity.y = _rb.linearVelocity.y;
        _rb.linearVelocity = velocity;

        if (_jumpRequested)
        {
            _jumpRequested = false;
            if (IsGrounded())
                _rb.AddForce(Vector3.up * jumpForce, ForceMode.Impulse);
        }
    }
}
```

**Настройка:** `Rigidbody` (Mass 1, Interpolate, Constraints → Freeze Rotation X/Z), `CapsuleCollider` (или Collider на дочернем объекте), слой земли в `groundMask`. Скрипт на том же объекте, что и `PlayerInput`.

---

## 6. OrbitCamera (камера от 3-го лица)

Не требует Cinemachine. Вешается на камеру. `Look` — действие типа `Value/Vector2` с привязкой **Mouse Delta** (`Delta` / `Scale` по вкусу).

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class OrbitCamera : MonoBehaviour
{
    [SerializeField] private Transform target;
    [SerializeField] private float distance = 5f;
    [SerializeField] private float sensitivity = 0.15f;
    [SerializeField] private float minPitch = -20f;
    [SerializeField] private float maxPitch = 70f;
    [SerializeField] private float targetHeight = 1.5f;
    [SerializeField] private float collisionRadius = 0.2f;
    [SerializeField] private LayerMask collisionMask;

    private float _yaw;
    private float _pitch = 15f;

    private void Start()
    {
        if (target) _yaw = transform.eulerAngles.y;
    }

    public void OnLook(InputAction.CallbackContext ctx)
    {
        if (!target || !ctx.performed) return;
        Vector2 delta = ctx.ReadValue<Vector2>() * sensitivity;
        _yaw += delta.x;
        _pitch = Mathf.Clamp(_pitch - delta.y, minPitch, maxPitch);
    }

    private void LateUpdate()
    {
        if (!target) return;

        Quaternion rotation = Quaternion.Euler(_pitch, _yaw, 0f);
        Vector3 pivot = target.position + Vector3.up * targetHeight;
        Vector3 dir = rotation * Vector3.back;
        float dist = distance;

        // Не даём камере провалиться сквозь стены
        if (Physics.SphereCast(pivot, collisionRadius, dir, out RaycastHit hit, distance,
                               collisionMask, QueryTriggerInteraction.Ignore))
            dist = Mathf.Max(0.5f, hit.distance);

        transform.SetPositionAndRotation(pivot + dir * dist, rotation);
    }
}
```

> `PlayerInput` и `OrbitCamera` должны быть на одном GameObject, либо перекиньте событие через `PlayerInput.onLook` / `Invoke Unity Events`. Проще: `PlayerInput` на игроке, `OrbitCamera` тоже на игроке (камера — дочерний объект), либо `PlayerInput` на камере.

---

## 7. Health + события

```csharp
using System;
using UnityEngine;

public class Health : MonoBehaviour
{
    [SerializeField] private int maxHealth = 100;
    [SerializeField] private bool destroyOnDeath = true;

    public int Current { get; private set; }
    public int Max => maxHealth;
    public bool IsDead => Current <= 0;

    /// <summary>(текущее, максимальное)</summary>
    public event Action<int, int> Changed;
    public event Action Died;

    private void Awake() => Current = maxHealth;

    public void TakeDamage(int amount)
    {
        if (IsDead || amount <= 0) return;

        Current = Mathf.Max(0, Current - amount);
        Changed?.Invoke(Current, maxHealth);

        if (IsDead)
        {
            Died?.Invoke();
            if (destroyOnDeath) Destroy(gameObject);
        }
    }

    public void Heal(int amount)
    {
        if (IsDead || amount <= 0) return;

        Current = Mathf.Min(maxHealth, Current + amount);
        Changed?.Invoke(Current, maxHealth);
    }
}
```

Использование:

```csharp
Health health = GetComponent<Health>();
health.Changed += (cur, max) => Debug.Log($"HP {cur}/{max}");
health.Died += () => GameManager.Instance.AddScore(10);
health.TakeDamage(25);
```

> **Важно:** если подписываетесь в `OnEnable`/`Start`, отписывайтесь в `OnDisable`/`OnDestroy`, иначе после уничтожения объекта подписчик будет держать ссылку и получит исключение или утечку.

---

## 8. Взаимодействие: IInteractable + PlayerInteractor

```csharp
using UnityEngine;

public interface IInteractable
{
    string Prompt { get; }              // текст подсказки, например "Открыть дверь"
    void Interact(GameObject interactor);
}
```

```csharp
using UnityEngine;
using UnityEngine.InputSystem;
using TMPro;

public class PlayerInteractor : MonoBehaviour
{
    [SerializeField] private Camera viewCamera;
    [SerializeField] private float range = 3f;
    [SerializeField] private LayerMask interactMask;
    [SerializeField] private TMP_Text promptLabel;

    private IInteractable _current;

    private void Awake()
    {
        if (!viewCamera) viewCamera = Camera.main;
        if (promptLabel) promptLabel.text = "";
    }

    private void Update()
    {
        _current = null;

        if (viewCamera && Physics.Raycast(viewCamera.transform.position, viewCamera.transform.forward,
                                          out RaycastHit hit, range, interactMask, QueryTriggerInteraction.Collide))
        {
            _current = hit.collider.GetComponentInParent<IInteractable>();
        }

        if (promptLabel)
            promptLabel.text = _current != null ? _current.Prompt : "";
    }

    // Вызывается через PlayerInput (действие Interact)
    public void OnInteract(InputAction.CallbackContext ctx)
    {
        if (ctx.performed && _current != null)
            _current.Interact(gameObject);
    }
}
```

Примеры реализаций:

```csharp
using UnityEngine;

// Дверь
public class Door : MonoBehaviour, IInteractable
{
    [SerializeField] private Transform doorPivot;
    [SerializeField] private float openAngle = 90f;
    [SerializeField] private float speed = 120f;
    [SerializeField] private AudioSource audioSource;
    [SerializeField] private AudioClip openClip;

    private bool _isOpen;
    private Quaternion _closedRotation;

    public string Prompt => _isOpen ? "Закрыть дверь" : "Открыть дверь";

    private void Awake() => _closedRotation = doorPivot.localRotation;

    public void Interact(GameObject interactor)
    {
        _isOpen = !_isOpen;
        if (audioSource && openClip) audioSource.PlayOneShot(openClip);
    }

    private void Update()
    {
        Quaternion target = _isOpen
            ? _closedRotation * Quaternion.Euler(0f, openAngle, 0f)
            : _closedRotation;

        doorPivot.localRotation = Quaternion.RotateTowards(doorPivot.localRotation, target, speed * Time.deltaTime);
    }
}
```

```csharp
using UnityEngine;

// Подбираемый предмет
public class PickupItem : MonoBehaviour, IInteractable
{
    [SerializeField] private ItemDefinition item;
    [SerializeField] private int count = 1;

    public string Prompt => $"Подобрать: {item.displayName}";

    public void Interact(GameObject interactor)
    {
        var inventory = interactor.GetComponent<Inventory>();
        if (inventory != null && inventory.Add(item, count))
            Destroy(gameObject);
    }
}
```

---

## 9. Стрельба: PlayerShoot

Луч из камеры в центр экрана. Попадание в объект с `Health` наносит урон, `Rigidbody` получает импульс.

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerShoot : MonoBehaviour
{
    [Header("Оружие")]
    [SerializeField] private Camera aimCamera;
    [SerializeField] private float range = 100f;
    [SerializeField] private int damage = 25;
    [SerializeField] private float fireCooldown = 0.2f;
    [SerializeField] private float impactForce = 150f;
    [SerializeField] private LayerMask hitMask = ~0;

    [Header("Эффекты")]
    [SerializeField] private ParticleSystem muzzleFlash;
    [SerializeField] private GameObject impactPrefab;   // префаб с ParticleSystem (Stop Action = Destroy)
    [SerializeField] private AudioSource audioSource;
    [SerializeField] private AudioClip shotClip;

    private float _nextFireTime;

    private void Awake()
    {
        if (!aimCamera) aimCamera = Camera.main;
    }

    // PlayerInput, действие Fire (ЛКМ)
    public void OnFire(InputAction.CallbackContext ctx)
    {
        if (!ctx.performed) return;
        if (Time.time < _nextFireTime) return;
        _nextFireTime = Time.time + fireCooldown;

        Shoot();
    }

    private void Shoot()
    {
        if (muzzleFlash) muzzleFlash.Play();
        if (audioSource && shotClip) audioSource.PlayOneShot(shotClip);

        Transform cam = aimCamera.transform;
        if (!Physics.Raycast(cam.position, cam.forward, out RaycastHit hit, range, hitMask,
                             QueryTriggerInteraction.Ignore))
            return;

        // Урон: компонент может быть на родителе коллайдера
        var health = hit.collider.GetComponentInParent<Health>();
        if (health) health.TakeDamage(damage);

        // Импульс физическому объекту
        if (hit.rigidbody)
            hit.rigidbody.AddForceAtPosition(cam.forward * impactForce, hit.point, ForceMode.Impulse);

        // Эффект попадания
        if (impactPrefab)
            Instantiate(impactPrefab, hit.point, Quaternion.LookRotation(hit.normal));
    }

    private void OnDrawGizmosSelected()
    {
        if (!aimCamera) return;
        Gizmos.color = Color.red;
        Gizmos.DrawRay(aimCamera.transform.position, aimCamera.transform.forward * range);
    }
}
```

**Настройка:** `hitMask` = слои `Shootable | Ground | Enemy` (не включать слой игрока). У бочки/врага — коллайдер и `Health`.

> Пробивание насквозь: `Physics.RaycastAll(...)` + сортировка по `hit.distance`, либо `Physics.RaycastNonAlloc` в переиспользуемый буфер (без аллокаций каждый выстрел).

---

## 10. UI: полоска HP, меню, пауза

### HealthBarUI (uGUI: Image Filled + TextMeshPro)

В Canvas: `Image` с `Image Type = Filled`, `Fill Method = Horizontal`, `Fill Origin = Left`; рядом `Text (TMP)`.

```csharp
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class HealthBarUI : MonoBehaviour
{
    [SerializeField] private Health target;
    [SerializeField] private Image fillImage;
    [SerializeField] private TMP_Text label;

    private void OnEnable()
    {
        if (!target) return;
        target.Changed += Refresh;
        Refresh(target.Current, target.Max);
    }

    private void OnDisable()
    {
        if (target) target.Changed -= Refresh;
    }

    private void Refresh(int current, int max)
    {
        if (fillImage) fillImage.fillAmount = max > 0 ? (float)current / max : 0f;
        if (label) label.text = $"{current} / {max}";
    }
}
```

Для HP-бара над врагом: Canvas в режиме `World Space`, `Billboard`-скрипт:

```csharp
using UnityEngine;

public class Billboard : MonoBehaviour
{
    [SerializeField] private Transform cameraTransform;

    private void LateUpdate()
    {
        if (!cameraTransform) cameraTransform = Camera.main.transform;
        transform.rotation = cameraTransform.rotation; // или forward = camera.forward
    }
}
```

### MainMenuUI (кнопки через код)

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UI;

public class MainMenuUI : MonoBehaviour
{
    [SerializeField] private Button playButton;
    [SerializeField] private Button quitButton;
    [SerializeField] private string gameSceneName = "Game";

    private void OnEnable()
    {
        playButton.onClick.AddListener(StartGame);
        quitButton.onClick.AddListener(QuitGame);
    }

    private void OnDisable()
    {
        playButton.onClick.RemoveListener(StartGame);
        quitButton.onClick.RemoveListener(QuitGame);
    }

    private void StartGame() => SceneManager.LoadScene(gameSceneName);

    private static void QuitGame()
    {
#if UNITY_EDITOR
        UnityEditor.EditorApplication.isPlaying = false;
#else
        Application.Quit();
#endif
    }
}
```

### PauseMenu (пауза + курсор)

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class PauseMenu : MonoBehaviour
{
    [SerializeField] private GameObject pausePanel;
    private bool _paused;

    private void Start() => SetPaused(false);

    // PlayerInput (Send Messages), действие Pause (Escape)
    public void OnPause(InputAction.CallbackContext ctx)
    {
        if (ctx.performed) SetPaused(!_paused);
    }

    public void SetPaused(bool paused)
    {
        _paused = paused;
        if (pausePanel) pausePanel.SetActive(paused);

        Time.timeScale = paused ? 0f : 1f;
        Cursor.lockState = paused ? CursorLockMode.None : CursorLockMode.Locked;
        Cursor.visible = paused;
    }

    public void Resume() => SetPaused(false);
    public void LoadMenu(string sceneName)
    {
        Time.timeScale = 1f;
        UnityEngine.SceneManagement.SceneManager.LoadScene(sceneName);
    }
}
```

> Кнопкам в паузе тоже нужен `EventSystem`; курсор должен быть разблокирован (см. `SetPaused`). Не меняйте `Time.timeScale` в `OnDestroy` без нужды — при загрузке сцены он сохраняется.

---

## 11. UI Toolkit: меню на UXML

**MainMenu.uxml**

```xml
<ui:UXML xmlns:ui="UnityEngine.UIElements">
    <ui:VisualElement class="menu">
        <ui:Label text="Моя игра" class="title" />
        <ui:Button name="play-button" text="Играть" />
        <ui:Button name="quit-button" text="Выход" />
    </ui:VisualElement>
</ui:UXML>
```

**MainMenu.uss**

```css
.menu {
    flex-grow: 1;
    justify-content: center;
    align-items: center;
    background-color: rgb(20, 20, 30);
}
.title {
    font-size: 48px;
    color: white;
    margin-bottom: 24px;
}
```

**MainMenu.cs** (на объекте с `UIDocument`, у которого `Source Asset` = UXML, `Panel Settings` = созданный PanelSettings)

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UIElements;

public class MainMenu : MonoBehaviour
{
    [SerializeField] private UIDocument document;
    [SerializeField] private string gameSceneName = "Game";

    private Button _playButton;
    private Button _quitButton;

    private void OnEnable()
    {
        VisualElement root = document.rootVisualElement;
        _playButton = root.Q<Button>("play-button");
        _quitButton = root.Q<Button>("quit-button");

        _playButton.clicked += OnPlay;
        _quitButton.clicked += OnQuit;
    }

    private void OnDisable()
    {
        if (_playButton != null) _playButton.clicked -= OnPlay;
        if (_quitButton != null) _quitButton.clicked -= OnQuit;
    }

    private void OnPlay() => SceneManager.LoadScene(gameSceneName);

    private void OnQuit()
    {
#if UNITY_EDITOR
        UnityEditor.EditorApplication.isPlaying = false;
#else
        Application.Quit();
#endif
    }
}
```

Обновление текста в UI Toolkit: `root.Q<Label>("score-label").text = $"Очки: {score}";`

---

## 12. Данные: ItemDefinition + Inventory

```csharp
using UnityEngine;

[CreateAssetMenu(menuName = "Game/Item", fileName = "NewItem")]
public class ItemDefinition : ScriptableObject
{
    public string displayName;
    [TextArea] public string description;
    public Sprite icon;
    public int maxStack = 99;
}
```

Создание: `Project → Create → Game → Item` → `Assets/_Project/Data/Items/`. **Помните:** изменения `ScriptableObject` в билде во время игры не сохраняются (это ассет, а не сейв).

```csharp
using System;
using System.Collections.Generic;
using UnityEngine;

[Serializable]
public class ItemStack
{
    public ItemDefinition item;
    public int count;
}

public class Inventory : MonoBehaviour
{
    [SerializeField] private int capacity = 12;
    [SerializeField] private List<ItemStack> items = new();

    public IReadOnlyList<ItemStack> Items => items;
    public event Action Changed;

    public bool Add(ItemDefinition item, int amount = 1)
    {
        if (!item || amount <= 0) return false;

        // 1. Докладываем в существующие стеки
        foreach (ItemStack stack in items)
        {
            if (stack.item != item || stack.count >= item.maxStack) continue;

            int toAdd = Mathf.Min(item.maxStack - stack.count, amount);
            stack.count += toAdd;
            amount -= toAdd;
            if (amount == 0) break;
        }

        // 2. Создаём новые стеки
        while (amount > 0 && items.Count < capacity)
        {
            int toAdd = Mathf.Min(item.maxStack, amount);
            items.Add(new ItemStack { item = item, count = toAdd });
            amount -= toAdd;
        }

        Changed?.Invoke();
        return amount == 0; // false, если не влезло
    }

    public bool Remove(ItemDefinition item, int amount = 1)
    {
        int total = 0;
        foreach (ItemStack s in items)
            if (s.item == item) total += s.count;

        if (total < amount) return false;

        for (int i = items.Count - 1; i >= 0 && amount > 0; i--)
        {
            if (items[i].item != item) continue;

            int take = Mathf.Min(items[i].count, amount);
            items[i].count -= take;
            amount -= take;

            if (items[i].count == 0) items.RemoveAt(i);
        }

        Changed?.Invoke();
        return true;
    }
}
```

---

## 13. GameManager (синглтон) и счёт

```csharp
using System;
using UnityEngine;

public class GameManager : MonoBehaviour
{
    public static GameManager Instance { get; private set; }

    public int Score { get; private set; }
    public event Action<int> ScoreChanged;

    private void Awake()
    {
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject);
            return;
        }

        Instance = this;
        DontDestroyOnLoad(gameObject); // живёт между сценами; только для корневых объектов
    }

    public void AddScore(int value)
    {
        Score += value;
        ScoreChanged?.Invoke(Score);
    }

    private void OnDestroy()
    {
        if (Instance == this) Instance = null;
    }
}
```

```csharp
// Подписчик-UI
public class ScoreUI : MonoBehaviour
{
    [SerializeField] private TMPro.TMP_Text label;

    private void OnEnable()
    {
        if (GameManager.Instance == null) return;
        GameManager.Instance.ScoreChanged += Refresh;
        Refresh(GameManager.Instance.Score);
    }

    private void OnDisable()
    {
        if (GameManager.Instance != null)
            GameManager.Instance.ScoreChanged -= Refresh;
    }

    private void Refresh(int score) => label.text = $"Очки: {score}";
}
```

> `DontDestroyOnLoad` создаёт дубли при каждом запуске сцены с нуля в редакторе — проверка `if (Instance != null && Instance != this)` обязательна. Если в Project Settings отключён Domain Reload, статический `Instance` может остаться от прошлого запуска — сбрасывайте его в `[RuntimeInitializeOnLoadMethod]` или не отключайте Domain Reload.

---

## 14. Сохранение и загрузка (JSON)

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using UnityEngine;

[Serializable]
public class SaveData
{
    public Vector3 playerPosition;
    public int score;
    public List<string> itemIds = new();
}

public static class SaveSystem
{
    private static string FilePath => Path.Combine(Application.persistentDataPath, "save.json");

    public static void Save(SaveData data)
    {
        string json = JsonUtility.ToJson(data, prettyPrint: true);
        File.WriteAllText(FilePath, json);
        Debug.Log($"Сохранено: {FilePath}");
    }

    public static SaveData Load()
    {
        if (!File.Exists(FilePath)) return new SaveData();

        try
        {
            return JsonUtility.FromJson<SaveData>(File.ReadAllText(FilePath)) ?? new SaveData();
        }
        catch (Exception e)
        {
            Debug.LogError($"Не удалось загрузить сохранение: {e.Message}");
            return new SaveData();
        }
    }

    public static bool HasSave() => File.Exists(FilePath);
    public static void Delete() { if (File.Exists(FilePath)) File.Delete(FilePath); }
}
```

Использование:

```csharp
// Сохранить
var data = new SaveData
{
    playerPosition = transform.position,
    score = GameManager.Instance.Score,
};
SaveSystem.Save(data);

// Загрузить
SaveData loaded = SaveSystem.Load();
transform.position = loaded.playerPosition;
```

- `Application.persistentDataPath` — на Windows `%USERPROFILE%\AppData\LocalLow\<Company>\<Product>`.
- `JsonUtility` работает с `[Serializable]` классами/структурами, публичными полями и `List<T>`; `Dictionary` не сериализует (храните списком пар). Для сложных случаев — `Newtonsoft Json` (пакет `com.unity.nuget.newtonsoft-json`).
- Для настроек (громкость, графика) проще `PlayerPrefs.SetFloat/GetFloat`.

---

## 15. Пул объектов

Вместо `Instantiate/Destroy` для пуль, частиц, врагов — переиспользование.

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class SimplePool : MonoBehaviour
{
    [SerializeField] private GameObject prefab;
    [SerializeField] private int prewarm = 10;

    private readonly Queue<GameObject> _pool = new();

    private void Awake()
    {
        for (int i = 0; i < prewarm; i++)
        {
            GameObject go = Instantiate(prefab, transform);
            go.SetActive(false);
            _pool.Enqueue(go);
        }
    }

    public GameObject Get(Vector3 position, Quaternion rotation)
    {
        GameObject go = _pool.Count > 0 ? _pool.Dequeue() : Instantiate(prefab, transform);
        go.transform.SetPositionAndRotation(position, rotation);
        go.SetActive(true);
        return go;
    }

    public void Release(GameObject go)
    {
        if (go == null) return;
        go.SetActive(false);
        _pool.Enqueue(go);
    }

    /// <summary>Вернуть в пул через delay секунд (например, для пули).</summary>
    public void ReleaseAfter(GameObject go, float delay) => StartCoroutine(ReleaseRoutine(go, delay));

    private IEnumerator ReleaseRoutine(GameObject go, float delay)
    {
        yield return new WaitForSeconds(delay);
        Release(go);
    }
}
```

Использование для пули:

```csharp
using UnityEngine;

public class Bullet : MonoBehaviour
{
    [SerializeField] private float speed = 40f;
    [SerializeField] private float lifeTime = 2f;
    [SerializeField] private int damage = 10;

    private SimplePool _pool;      // назначить при выдаче из пула
    private Vector3 _direction;

    public void Launch(Vector3 direction, SimplePool pool)
    {
        _direction = direction.normalized;
        _pool = pool;
        _pool.ReleaseAfter(gameObject, lifeTime);
    }

    private void Update()
    {
        // В реальном проекте лучше Raycast/SphereCast, чтобы не «проскочить» сквозь стену
        transform.position += _direction * (speed * Time.deltaTime);
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.TryGetComponent(out Health health)) health.TakeDamage(damage);
        if (_pool) _pool.Release(gameObject);
    }
}
```

> При возврате в пул сбрасывайте состояние: скорость `Rigidbody`, партиклы (`Clear()`), таймеры. Иначе объект «вспомнит» прошлую жизнь.

---

## 16. Триггеры и зоны урона

```csharp
using UnityEngine;

// Зона, наносящая урон каждые interval секунд, пока игрок внутри
[RequireComponent(typeof(Collider))]
public class DamageZone : MonoBehaviour
{
    [SerializeField] private int damagePerTick = 10;
    [SerializeField] private float interval = 1f;
    [SerializeField] private string targetTag = "Player";

    private float _nextTickTime;

    private void Awake() => GetComponent<Collider>().isTrigger = true;

    private void OnTriggerStay(Collider other)
    {
        if (!other.CompareTag(targetTag)) return;
        if (Time.time < _nextTickTime) return;

        _nextTickTime = Time.time + interval;
        if (other.TryGetComponent(out Health health)) health.TakeDamage(damagePerTick);
    }
}
```

```csharp
// Подбор монетки/патронов по триггеру
public class AmmoPickup : MonoBehaviour
{
    [SerializeField] private int amount = 30;

    private void OnTriggerEnter(Collider other)
    {
        if (!other.CompareTag("Player")) return;
        Debug.Log($"+{amount} патронов");
        Destroy(gameObject);
    }
}
```

- `OnTriggerEnter` вызывается, если **у одного из объектов есть `Rigidbody`** (у `CharacterController` — есть неявный) и у одного включён `Is Trigger`.
- У пуль: `Rigidbody` с `Collision Detection = Continuous Dynamic` или ручной `SphereCast` в `Update` — надёжнее.

---

## 17. EnemyChase (NavMesh) и простой FSM

Пакет **AI Navigation** → на уровне объект с **`NavMeshSurface`** → `Bake`. Врагу — `NavMeshAgent`.

```csharp
using UnityEngine;
using UnityEngine.AI;

[RequireComponent(typeof(NavMeshAgent))]
public class EnemyChase : MonoBehaviour
{
    [SerializeField] private Transform target;
    [SerializeField] private float attackRange = 1.8f;
    [SerializeField] private float loseTargetRange = 16f;
    [SerializeField] private int damage = 10;
    [SerializeField] private float attackCooldown = 1.2f;

    private NavMeshAgent _agent;
    private float _nextAttackTime;

    private void Awake() => _agent = GetComponent<NavMeshAgent>();

    private void Start()
    {
        if (!target)
        {
            GameObject player = GameObject.FindWithTag("Player");
            if (player) target = player.transform;
        }
    }

    private void Update()
    {
        if (!target) return;

        float dist = Vector3.Distance(transform.position, target.position);

        if (dist > loseTargetRange)
        {
            _agent.ResetPath();
            return;
        }

        if (dist > attackRange)
        {
            _agent.isStopped = false;
            _agent.SetDestination(target.position);
        }
        else
        {
            _agent.isStopped = true;
            if (Time.time >= _nextAttackTime)
            {
                _nextAttackTime = Time.time + attackCooldown;
                if (target.TryGetComponent(out Health health))
                    health.TakeDamage(damage);
            }
        }
    }
}
```

### Простая стейт-машина (enum + switch)

```csharp
using UnityEngine;

public enum EnemyState { Idle, Patrol, Chase, Attack, Dead }

public class EnemyStateMachine : MonoBehaviour
{
    [SerializeField] private float detectRange = 10f;
    [SerializeField] private float attackRange = 2f;

    private EnemyState _state = EnemyState.Idle;
    private Transform _target;

    private void Start()
    {
        GameObject player = GameObject.FindWithTag("Player");
        if (player) _target = player.transform;
    }

    private void Update()
    {
        switch (_state)
        {
            case EnemyState.Idle:
                if (PlayerInRange(detectRange)) _state = EnemyState.Chase;
                break;

            case EnemyState.Chase:
                if (!_target || !PlayerInRange(detectRange * 1.5f)) { _state = EnemyState.Idle; break; }
                if (PlayerInRange(attackRange)) _state = EnemyState.Attack;
                else MoveTowardsTarget();
                break;

            case EnemyState.Attack:
                if (!PlayerInRange(attackRange)) _state = EnemyState.Chase;
                else Attack();
                break;

            case EnemyState.Dead:
                break;
        }
    }

    private bool PlayerInRange(float range) =>
        _target && Vector3.Distance(transform.position, _target.position) <= range;

    private void MoveTowardsTarget() { /* движение / NavMeshAgent.SetDestination */ }
    private void Attack() { /* урон раз в кулдаун */ }

    public void Die() => _state = EnemyState.Dead;
}
```

> Для роста проекта лучше вынести каждый стейт в отдельный класс (`IEnemyState` с `Enter/Tick/Exit`) или использовать готовые решения (NodeCanvas, Behavior Designer, Unity Behavior).

---

## 18. Animator из кода

Параметры в `Animator Controller` должны называться так же: `Speed` (Float), `IsGrounded` (Bool), `Jump` (Trigger), `Attack` (Trigger).

```csharp
using UnityEngine;

[RequireComponent(typeof(Animator))]
public class CharacterAnimator : MonoBehaviour
{
    private static readonly int SpeedId = Animator.StringToHash("Speed");
    private static readonly int GroundedId = Animator.StringToHash("IsGrounded");
    private static readonly int JumpId = Animator.StringToHash("Jump");
    private static readonly int AttackId = Animator.StringToHash("Attack");

    private Animator _animator;

    private void Awake() => _animator = GetComponent<Animator>();

    public void SetMove(float speed) => _animator.SetFloat(SpeedId, speed, 0.1f, Time.deltaTime);
    public void SetGrounded(bool grounded) => _animator.SetBool(GroundedId, grounded);
    public void Jump() => _animator.SetTrigger(JumpId);
    public void Attack() => _animator.SetTrigger(AttackId);

    // Переход в состояние по имени с кроссфейдом (например, из Any State в Attack)
    public void PlayState(string stateName, float fade = 0.1f) => _animator.CrossFade(stateName, fade);
}
```

Полезно:

- `SetFloat(id, value, dampTime, deltaTime)` — плавный переход без ручного `Lerp`.
- `SetTrigger` сбрасывается сам после перехода; `ResetTrigger`, если нужно отменить.
- `AnimatorStateInfo info = _animator.GetCurrentAnimatorStateInfo(0); info.IsName("Attack")`, `info.normalizedTime`.
- События анимации (`Animation Events`) — вызвать метод на компоненте в нужный момент клипа (например, нанести урон в середине удара).

---

## 19. Корутины, кулдаун, таймеры

```csharp
using System.Collections;
using UnityEngine;

public class CooldownExample : MonoBehaviour
{
    [SerializeField] private float cooldown = 1.5f;
    private float _nextTime;

    public bool CanUse => Time.time >= _nextTime;

    public bool TryUse()
    {
        if (!CanUse) return false;
        _nextTime = Time.time + cooldown;
        return true;
    }

    // Корутина: выполняется по кадрам, не блокирует игру
    private IEnumerator SpawnWave()
    {
        for (int i = 0; i < 5; i++)
        {
            Debug.Log($"Враг {i}");
            yield return new WaitForSeconds(0.5f);
        }

        yield return new WaitForSecondsRealtime(1f); // не зависит от Time.timeScale
        Debug.Log("Волна закончилась");
    }

    private void Start() => StartCoroutine(SpawnWave());

    // Остановить конкретную корутину / все
    // StopCoroutine(SpawnWave());  // работает, если сохранить ссылку: Coroutine c = StartCoroutine(...)
    // StopAllCoroutines();
}
```

- `yield return null` — следующий кадр; `WaitForSeconds` — игровое время; `WaitForSecondsRealtime` — реальное; `WaitForEndOfFrame` — после отрисовки; `WaitForFixedUpdate` — следующий шаг физики.
- `yield return otherCoroutine` — дождаться вложенной корутины; `AsyncOperation` (загрузка сцены) тоже можно.
- Для сложной асинхронности — `UniTask` (пакет) или `async/await` с `Awaitable` (Unity 2023+/6).

---

## 20. Мелкие полезные сниппеты

```csharp
// Плавное приближение к цели (экспоненциальное сглаживание, не зависит от FPS)
transform.position = Vector3.Lerp(transform.position, targetPos, 1f - Mathf.Exp(-10f * Time.deltaTime));

// Равномерное движение к цели
transform.position = Vector3.MoveTowards(transform.position, targetPos, speed * Time.deltaTime);
transform.rotation = Quaternion.RotateTowards(transform.rotation, targetRot, turnSpeed * Time.deltaTime);

// Сглаженная пружина (камера, плавное следование)
float velocity = 0f;
float smoothed = Mathf.SmoothDamp(current, target, ref velocity, 0.2f);

// Угол/направление в 2D
Vector2 dir = (target.position - transform.position).normalized;
float angle = Mathf.Atan2(dir.y, dir.x) * Mathf.Rad2Deg;

// Случайная точка на сфере/в круге
Vector3 randomDir = Random.onUnitSphere;
Vector2 randomCircle = Random.insideUnitCircle * radius;

// Проверка «находится ли в пределах дистанции»
if (Vector3.SqrMagnitude(target.position - transform.position) < range * range) { }

// Уничтожить всё в радиусе с тегом
Collider[] hits = Physics.OverlapSphere(transform.position, 5f, LayerMask.GetMask("Enemy"));
foreach (Collider c in hits) Destroy(c.gameObject);

// Дочерние объекты
foreach (Transform child in transform) { /* ... */ }

// Мгновенный поиск всех объектов типа (редко, в Start/Awake)
var allHealth = FindObjectsByType<Health>(FindObjectsSortMode.None); // Unity 2022.2+

// Выключить/включить компонент
_col.enabled = false;

// Слой объекта
gameObject.layer = LayerMask.NameToLayer("Enemy");
```

### Отладка

```csharp
Debug.Log("Сообщение");
Debug.LogWarning("Предупреждение");
Debug.LogError("Ошибка", this);   // this — подсветит объект в Console
Debug.Log($"HP: {health.Current}/{health.Max}");

Debug.DrawRay(transform.position, transform.forward * 5f, Color.red, 1f); // видно в Scene
Debug.Break(); // пауза при вызове
```

```csharp
// Gizmos — визуализация радиусов/дистанций в Scene View
private void OnDrawGizmosSelected()
{
    Gizmos.color = Color.yellow;
    Gizmos.DrawWireSphere(transform.position, 3f);
}
```

### Кастомное событие для Inspector (UnityEvent)

```csharp
using System;
using UnityEngine;
using UnityEngine.Events;

[Serializable] public class IntEvent : UnityEvent<int> { }

public class ScoreHolder : MonoBehaviour
{
    public IntEvent onScoreChanged; // в Inspector: On Score Changed () → + → выбрать метод
    public void SetScore(int value) => onScoreChanged?.Invoke(value);
}
```

---

**Куда дальше:** добавить `Cinemachine`, `Timeline`, `Addressables` (загрузка ассетов из бандлов), `Unity Test Framework` (тесты) и `Unity Cloud Build` / CI. Но сначала — соберите маленькую игру с этими скриптами: контроллер, стрельба, HP, UI, счёт, сохранение.
