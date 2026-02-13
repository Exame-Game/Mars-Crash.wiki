# Unity C# Coding Conventions

This guide outlines the standard C# coding conventions for Unity development.

---

## 1. Naming Conventions (Casing)

| Element                        | Casing     | Example              |
| ------------------------------ | ---------- | -------------------- |
| Classes & Structs              | PascalCase | `PlayerController`   |
| Interfaces                     | `I` prefix + PascalCase | `IDamageable` |
| Methods                        | PascalCase (verb first) | `CalculateDamage` |
| Public Fields & Properties     | PascalCase | `MaxHealth`          |
| Enums (name & values)          | PascalCase | `GameState.Playing`  |
| Private Fields                 | `_` prefix + camelCase  | `_currentHealth` |
| Local Variables & Parameters   | camelCase  | `totalDamage`        |

### Examples

```csharp
// Classes and Structs
public class PlayerController : MonoBehaviour { }
public struct HitResult { }

// Interfaces
public interface IDamageable
{
    void TakeDamage(float amount);
}

// Methods — start with a verb
public void CalculateDamage() { }
private bool CheckLineOfSight() { }

// Public fields and properties
public float MaxHealth;
public int Score { get; private set; }

// Enums
public enum GameState
{
    MainMenu,
    Playing,
    Paused,
    GameOver
}

// Private fields
private float _currentHealth;
private bool _isGrounded;

// Local variables and parameters
public void ApplyDamage(float incomingDamage)
{
    float totalDamage = incomingDamage * _damageMultiplier;
}
```

---

## 2. Variables and Fields

- Use **nouns** for variable names, except for booleans.
- Prefix **booleans** with a verb (`is`, `has`, `can`, `should`, etc.).
- Avoid abbreviations unless used in math or loops (`i`, `j`).
- **One declaration per line** for readability.
- **Constants** use a `k_` prefix with PascalCase.
- **Statics** use an `s_` prefix.

### Examples

```csharp
public class Player : MonoBehaviour
{
    // Nouns for regular variables
    private float _health;
    private int _ammoCount;
    private Vector3 _spawnPosition;

    // Booleans prefixed with a verb
    private bool _isDead;
    private bool _hasDamageMultiplier;
    private bool _canJump;
    private bool _shouldRespawn;

    // Constants with k_ prefix
    private const float k_Gravity = -9.81f;
    private const int k_MaxRetries = 3;

    // Statics with s_ prefix
    private static int s_PlayerCount;
    private static Player s_ActivePlayer;

    // One declaration per line
    // Good
    private float _moveSpeed;
    private float _rotationSpeed;
    private float _jumpForce;

    // Bad — avoid this
    // private float _moveSpeed, _rotationSpeed, _jumpForce;

    // Avoid abbreviations
    // Good
    private float _horizontalVelocity;
    // Bad
    // private float _hVel;

    // Exception: math and loop variables
    public Vector3 CalculateTrajectory()
    {
        for (int i = 0; i < 10; i++)
        {
            float t = i / 10f;
        }

        return Vector3.zero;
    }
}
```

---

## 3. Formatting and Structure

### Allman Style Braces

Braces always go on a **new line**, aligned with the parent statement.

```csharp
// Good — Allman style
public class EnemyAI : MonoBehaviour
{
    public void Patrol()
    {
        if (_hasTarget)
        {
            Chase();
        }
    }
}

// Bad — K&R style (do not use)
// public class EnemyAI : MonoBehaviour {
//     public void Patrol() {
//     }
// }
```

### Single-Line If Statements

Single-line `if` statements do **not** use curly brackets. Place the logic on a new, indented line below the condition.

```csharp
// Good
if (_isDead)
    return;

if (_hasTarget)
    Chase();

// Bad — curly brackets on single-line
// if (_isDead)
// {
//     return;
// }

// Bad — same line
// if (_isDead) return;
```

### Invert If Statements (Early Return)

Invert conditions and return early to reduce nesting.

```csharp
// Good — inverted / early return
public void TakeDamage(float amount)
{
    if (_isDead)
        return;

    if (_isInvincible)
        return;

    _currentHealth -= amount;

    if (_currentHealth <= 0)
        Die();
}

// Bad — deeply nested
// public void TakeDamage(float amount)
// {
//     if (!_isDead)
//     {
//         if (!_isInvincible)
//         {
//             _currentHealth -= amount;
//
//             if (_currentHealth <= 0)
//             {
//                 Die();
//             }
//         }
//     }
// }
```

### Explicit Access Modifiers

Always specify access level modifiers, even when `private` is the default.

```csharp
// Good
private int _score;
private void ResetScore() { }
public float MaxHealth;
protected virtual void OnDeath() { }

// Bad — implicit private
// int _score;
// void ResetScore() { }
```

### Avoid Redundant Initializers

Do not set variables to their type's default value.

```csharp
// Good
private int _score;
private bool _isReady;
private float _timer;
private string _playerName;
private GameObject _target;

// Bad — redundant
// private int _score = 0;
// private bool _isReady = false;
// private float _timer = 0f;
// private string _playerName = null;
// private GameObject _target = null;
```

### Use `[SerializeField]` for Inspector-Editable Private Fields

Keep fields private while still exposing them in the Unity Inspector.

```csharp
public class Rotator : MonoBehaviour
{
    [SerializeField] private Vector3 _axis;
    [SerializeField] private float _speed;

    private void Update()
    {
        transform.rotation *= Quaternion.Euler(_axis * (_speed * Time.deltaTime));
    }
}
```

### Remove Empty Unity Lifecycle Methods

Empty `Start`, `Update`, `Awake`, etc. still get called by Unity and waste performance. Delete them if unused.

```csharp
// Good — no empty methods
public class Pickup : MonoBehaviour
{
    [SerializeField] private int _value;

    public int Collect()
    {
        gameObject.SetActive(false);
        return _value;
    }
}

// Bad — empty lifecycle methods
// public class Pickup : MonoBehaviour
// {
//     void Start() { }
//     void Update() { }
//
//     public int Collect()
//     {
//         gameObject.SetActive(false);
//         return _value;
//     }
// }
```

---

## Full Example

A complete script following all conventions:

```csharp
using UnityEngine;

public class Projectile : MonoBehaviour
{
    [SerializeField] private float _speed;
    [SerializeField] private float _lifetime;
    [SerializeField] private int _damage;
    [SerializeField] private LayerMask _hitLayers;

    private const float k_MinSpeed = 1f;

    private static int s_ActiveProjectileCount;

    private bool _hasHit;
    private float _spawnTime;
    private Rigidbody _rigidbody;

    private void Awake()
    {
        _rigidbody = GetComponent<Rigidbody>();
        _spawnTime = Time.time;
        s_ActiveProjectileCount++;
    }

    private void Update()
    {
        if (_hasHit)
            return;

        if (Time.time - _spawnTime > _lifetime)
            Destroy(gameObject);
    }

    private void FixedUpdate()
    {
        if (_hasHit)
            return;

        _rigidbody.linearVelocity = transform.forward * Mathf.Max(_speed, k_MinSpeed);
    }

    private void OnCollisionEnter(Collision collision)
    {
        if (_hasHit)
            return;

        if ((_hitLayers & (1 << collision.gameObject.layer)) == 0)
            return;

        _hasHit = true;

        if (collision.gameObject.TryGetComponent(out IDamageable target))
            target.TakeDamage(_damage);

        Destroy(gameObject);
    }

    private void OnDestroy()
    {
        s_ActiveProjectileCount--;
    }
}
```
