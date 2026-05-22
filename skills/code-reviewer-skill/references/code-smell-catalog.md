# Code smell catalog (cross-language)

> Riferimento rapido di smell ricorrenti con esempi Java/TypeScript/Python e
> refactor suggerito.

## Smell 1: Long Method

**Sintomo:** funzione > 50 righe, fa più cose.

```java
// ❌ Smell
public Order processOrder(Cart cart, User user) {
    // 80 righe: validate, compute total, apply discount, create payment,
    // send email, log, return
}

// ✅ Refactor (Extract Method)
public Order processOrder(Cart cart, User user) {
    validate(cart, user);
    var total = computeTotal(cart);
    var discount = applyDiscount(total, user);
    var payment = createPayment(discount, user);
    notifyAndLog(payment);
    return Order.from(payment);
}
```

## Smell 2: Large File

**Sintomo:** file > 800 righe, sceglie troppi concept.

**Refactor:** Split per concern. Es. `UserService.ts` 1200 righe →
`UserAuthService.ts` + `UserProfileService.ts` + `UserPreferencesService.ts`.

## Smell 3: Deep Nesting

**Sintomo:** if/for annidati > 4 livelli.

```python
# ❌ Smell
for u in users:
    if u.active:
        for r in u.roles:
            if r.name == 'admin':
                for p in r.permissions:
                    if p.scope == 'global':
                        print(p)

# ✅ Refactor (early return + list comprehension)
admin_global_perms = [
    p for u in users if u.active
    for r in u.roles if r.name == 'admin'
    for p in r.permissions if p.scope == 'global'
]
for p in admin_global_perms:
    print(p)
```

## Smell 4: Magic Number / String

**Sintomo:** literal non-spiegato nel codice.

```ts
// ❌ Smell
if (user.age >= 18 && user.balance > 100) { ... }

// ✅ Refactor
const ADULT_AGE = 18;
const MIN_BALANCE_EUR = 100;
if (user.age >= ADULT_AGE && user.balance > MIN_BALANCE_EUR) { ... }
```

## Smell 5: Duplicated Code

**Sintomo:** stesso blocco in 2+ posti.

**Refactor:** Extract Method/Function. Se duplicazione cross-class, valuta
Strategy pattern o utility module.

## Smell 6: Bad Naming

**Sintomo:** `tmp`, `data`, `result`, `helper`, `manager`, `processor`.

**Refactor:** nome che descrive **il dominio**, non l'implementazione.

```java
// ❌ Smell
List<Object> data = userService.process(input);

// ✅ Refactor
List<EmailDeliveryReport> deliveryReports = emailDeliveryService.sendBatch(recipients);
```

## Smell 7: Primitive Obsession

**Sintomo:** pass-around `String` per email, money, ID, ecc.

```java
// ❌ Smell
sendEmail(String to, String from, BigDecimal amount, String currency)

// ✅ Refactor (Value Object)
record Email(String value) {
    public Email { Objects.requireNonNull(value); validateFormat(value); }
}
record Money(BigDecimal amount, Currency currency) { ... }
sendEmail(Email to, Email from, Money amount)
```

## Smell 8: Feature Envy

**Sintomo:** metodo usa più i campi di un'altra classe che della propria.

**Refactor:** sposta metodo nella classe "envied".

## Smell 9: God Class

**Sintomo:** classe > 800 righe, > 20 metodi pubblici.

**Refactor:** split per responsibility (SRP — Single Responsibility Principle).

## Smell 10: Comment as Deodorant

**Sintomo:** commento che spiega cosa fa il codice (perché il codice non è
self-documenting).

```python
# ❌ Smell
# Increment counter if active
if u.active:
    cnt += 1

# ✅ Refactor (extract method con nome parlante)
if is_active_member(u):
    active_member_count += 1
```

I commenti dovrebbero spiegare **perché**, non **cosa**. Il codice spiega il
cosa.

## Smell 11: Mutation

**Sintomo:** funzione che mutate input.

```ts
// ❌ Smell
function addToCart(cart: Item[], item: Item) {
    cart.push(item); // mutate input
    return cart;
}

// ✅ Refactor
function addToCart(cart: ReadonlyArray<Item>, item: Item): Item[] {
    return [...cart, item];
}
```

## Smell 12: Untested Branch

**Sintomo:** if/else con un branch non coperto da test.

**Refactor:** aggiungi test che esercita il branch mancante (jacoco / istanbul
report aiuta a identificare).
