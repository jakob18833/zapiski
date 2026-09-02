# Zapiski

## Rsync

```
rsync -av --info=progress2 source/file destination/
```

- `-a` = archive mode (preserve permissions, symlinks)
- `--progress` = per file progress
- `--info=progress2` = overall progress
- `--partial` = resume interrupted transfers
- `-e ssh` = over ssh
- `-z` = use compression (over ssh)

---

## Java Access Modifiers

For classes:

**Access Levels**

| Modifier      | Class | Package | Subclass | World |
|---------------|-------|---------|----------|-------|
| `public`      | Y     | Y       | Y        | Y     |
| `protected`   | Y     | Y       | Y        | N     |
| *no modifier* | Y     | Y       | N        | N     |
| `private`     | Y     | N       | N        | N     |

*Note: subclasses can be anywhere, not necessarily inside the same package*

For interface fields and methods:

1. Fields are implicitly `public static final`
2. Methods are implicitly `public abstract`
3. `default` methods provide an implementation, which can be overridden
4. `static` methods are standalone methods and are not inherited
5. `private` methods are internal helpers and are not visible outside

---

## Java Stream

### Stream Map Operations

#### `map()`

1-to-1 transform. Output has same number of elements.

```java
List.of("alice", "bob").stream()
    .map(String::toUpperCase)
    .toList();  // ["ALICE", "BOB"]
```

#### `flatMap()`

Each element maps to a stream, all streams are then flattened into one.

```java
List.of(List.of(1,2), List.of(3,4)).stream()
    .flatMap(Collection::stream)
    .toList();  // [1, 2, 3, 4]
```

#### `mapToInt()` / `mapToLong()` / `mapToDouble()`

Converts to a primitive stream — avoids boxing and unlocks `sum()`, `average()`, `min()`, `max()`.

```java
List.of("hello", "world").stream()
    .mapToInt(String::length)
    .sum();  // 10
```

#### `mapToObj()`

Reverse of `mapToInt` — goes from a primitive stream back to an object stream.

```java
IntStream.range(0, 3)
         .mapToObj(i -> "item" + i)
         .toList();  // ["item0", "item1", "item2"]
```

#### `flatMapToInt()` / `flatMapToDouble()`

`flatMap` directly into a primitive stream, skipping boxing.

```java
List.of(new int[]{1,2}, new int[]{3,4}).stream()
    .flatMapToInt(Arrays::stream)
    .sum();  // 10
```

---

### Stream Reduce Operations

#### `reduce()` with identity

Folds all elements into one value starting from the identity.

```java
List.of(1, 2, 3, 4).stream()
    .reduce(0, Integer::sum);  // 10
```

#### `reduce()` without identity

Returns `Optional` in case the stream is empty.

```java
.reduce((acc, x) -> acc + x)  // Optional<Integer>
```

#### `collect()` — practical reduce

Use this when folding into a collection or complex structure.

```java
.collect(Collectors.toList())
.collect(Collectors.joining(", "))
.collect(Collectors.groupingBy(String::length))
```

#### map + reduce

```java
List.of("hello", "world", "hi").stream()
    .mapToInt(String::length)  // map
    .sum();                    // reduce
```

#### Built-in reducers on primitive streams

Shortcuts for common reduce patterns — prefer these over manual `reduce()`.

```java
intStream.sum();
intStream.average();           // OptionalDouble
intStream.min() / .max();      // OptionalInt
intStream.count();
intStream.summaryStatistics(); // all at once
```

---

## Java Pass by Value / Reference

Java je vedno pass-by-value. V primeru primitivnih tipov se vrednost skopira. V primeru objektov se skopira naslov do objekta.

Argument se obnaša kot C-jevski pointer - ko ga bomo dereferencirali in spremenili neko polje objekta se bo sprememba poznala tudi na klicoči funkciji.

```java
public class Primer1 {
    public static class A {
        public int polje = 1;
        public A() {}
    }
    public static void spremeniPolje(A a) {
        a.polje = 5;
        System.out.println(a.polje);
    }
    public static void main(String[] args) {
        A a = new A();
        spremeniPolje(a);
        System.out.println(a.polje);
    }
}
```

Če pa bomo vanj shranili nov objekt, kot npr:

```java
public class Primer2 {
    public static class A {
        public int polje = 1;
        public A() {}
    }
    public static void spremeniObjekt(A a) {
        a = new A();
        System.out.println(a.polje);
    }
    public static void main(String[] args) {
        A a = new A();
        a.polje = 10;
        spremeniObjekt(a);
        System.out.println(a.polje);
    }
}
```

pa se vanj v resnici shrani kazalec na novo ustvarjeni objekt. Spremembe niso več usklajene.


### Java weld CDI

EL = expression language, za uporabno beanov v spletnih straneh (.xhtml)
ejb = enterprise java beans
Razlicni clienti lahko vidijo razlicne instance beana
Definiran mora biti natanko en mozen bean za vsak @Inject
Bean je definiran z:
- **bean types**
    Client ga vidi. Je informacija o tipu objekta (classu) - super object / interface rekurzivno + Object.
    Omeji to z @Typed(Shop.class)

- **qualifiers**
    Ko samo bean type ni dovolj za razločitev dvoumnosti.
    Definiraš qualifier:
    ```@Qualifier
    @Target({TYPE, METHOD, PARAMETER, FIELD})
    @Retention(RUNTIME)
    public @interface CreditCard {}
    ```
    potem zahtevamo ta qualifier:
    `@Inject @CreditCard CreditCardProcessor cp;`
  
- **scope**
    Bean živi v svojem scopu, kjer je, dokler se scope ne ugasne. Ne da se ga manualno odstraniti. 
    Po defaultu biva v "dependent pseudo-scopu" - vezan je na objekt, v katerega je injectan.
    - @RequestScoped — one instance per HTTP request (or per non-HTTP invocation boundary). Destroyed when the request ends. 
    RequestContextController.activate() / deactivate()

    - @SessionScoped — one instance per HTTP session. Must be Serializable. Destroyed on session invalidation/timeout.
    Limited to HTTP. Needs to be Serializable in case server needs to free memory or send to other worker nodes.
    Note: @Inject fields can usually be serialized, because they are actually CDI proxies and not real objects.
    - @ApplicationScoped — one instance per application (effectively a singleton). Shared across all users/requests. Needs not to be serializable.
    - @ConversationScoped — developer-controlled lifespan within a session. You explicitly call Conversation.begin() / Conversation.end(). Useful for multi-step flows. Also requires Serializable.
  
- (opt.) **EL name**
    Za referenciranje v zunanjem kontekstu. Uporabiš @Named("asd")
- **alternatives**
    Ob deployu lahko specificiramo, katero izmed alternativ uporabiti. Še ena metoda za izbiro beana. (META-INF/beans.xml)
    Anotiran z @Priority bo globalno vklopljen.
- **interceptor bindings**
    Koda, ki se aplicira na več beanov (logging, validation..)
    ```
    @InterceptorBinding
    @Target({METHOD, TYPE})
    @Retention(RUNTIME)
    public @interface Logged {}
    ```
    implementacija:
    ```
    @Interceptor
    @Logged
    public class LoggingInterceptor { .. }
    ```
    Zdej samo uporabis @Logged in dela. Vsakic ko se poklice metoda, gre najprej cez ta interceptor. Obstajajo še drugi tipi interceptorjev, timeout in lifecycle callback interceptors.

- **implementation**


#### JPA = Jakarta persistence API (mapping to SQL)
- @Entity = database table (JPA)
- @ManyToOne
- persistence.xml - configuration

- @PersistenceContext(unitName = "asd")
    Select the name of the configuration in persistence.xml 
    (if you have multiple databases)


#### JSF = jakarta server faces (web ui framework)

#### JTA = java transaction API


#### Special annotations

@Produces - when you want an (external) object to be CDI managed. (example JPA entityManager)

@Stateless - hold no state, can be injected

@Transactional - handle performing sequential tasks, with
rollback if any of them fails. Uses JTA internally.
---

## Java Reactor

### Hot and Cold

What happens when you resubscribe?

- **Cold flux** (`Flux.range`, `Flux.just`, `Flux.fromIterable`) — resubscribing restarts from the beginning
- **Hot flux** (Sinks, ConnectableFlux, event streams) — resubscribing just starts receiving from that point forward, past items are gone

### Combining Fluxes

1. `Flux.merge` - just combines the input streams into one
2. `Flux.mergeSequential` - combines inputs, but only publishes from the first until it completes. Then, it publishes buffered input from the second one and continues to publish from the second one, until that also completes, and so on.
3. `Flux.concat` - subscribes to first one, when that finishes, subscribe to second and so on. Unlike `mergeSequential`, items published on a flux before it was subscribed to are lost. Good for ordered sources, where one should finish before the next should start.
4. `Flux.zip` - waits for all of the sources to publish at least one item. Then publishes the combined version of all publishers' first item. When the slowest flux publishes its second item, it publishes the combined version of all publishers' second item.
5. `Flux.combineLatest` - waits for all fluxes to publish at least one item. When any of the sources emit, it publishes the combined version with the latest known values of fluxes.

### `subscribeOn` and `publishOn`

**`subscribeOn(Scheduler s1)`** — Od začetka fluksa, pa do prvega `publishOn()` velja `s1`. Nesmiselno je specificirati večkrat.

**`publishOn()`** — Zamenjaj execution context samo od te točke naprej.

#### Checked and Unchecked Casts

When we cast generics, the JVM (because of type erasure) cannot check if the cast was allowed or not at cast time. We get an error later, when doing some operations on the object. That is called an unchecked cast.

---

## Java `instanceof` Checks

#### 1. Classic `instanceof`

The original operator — tests if an object is an instance of a type, then you cast manually in a separate step.

```java
Object obj = new String("hello");

if (obj instanceof String) {
    String s = (String) obj; // manual cast
    System.out.println(s.toUpperCase());
}
```

#### 2. Pattern Matching (Java 16+)

Java 16 introduced binding variables — the cast happens automatically inside the if-block. No separate cast needed.

```java
Object obj = new String("hello");

if (obj instanceof String s) {
    // s is already a String here
    System.out.println(s.toUpperCase());
}
```

#### 3. Negated `instanceof` (Guard Clause)

Useful for guard clauses — bail out early if the type doesn't match instead of nesting deep if-blocks.

```java
Object obj = getSomeValue();

if (!(obj instanceof Number)) {
    return; // guard clause
}

Number n = (Number) obj;
System.out.println(n.doubleValue());
```

#### 4. Switch Expression with Type Patterns (Java 21+)

Java 21 (JEP 441) — match multiple types in one clean switch. Each case gets an auto-bound variable.

```java
Object obj = getValue();

String result = switch (obj) {
    case Integer i -> "int: " + i;
    case Double  d -> "dbl: " + d;
    case String  s -> "str: " + s.toUpperCase();
    default        -> "other";
};
```

#### 5. Sealed Classes + Exhaustive Switch (Java 17+/21+)

When the hierarchy is sealed, the compiler knows all subtypes — no default needed and you get exhaustiveness checking.

```java
sealed interface Shape
    permits Circle, Rect, Triangle {}

double area(Shape s) {
    return switch (s) {
        case Circle   c -> Math.PI * c.r() * c.r();
        case Rect     r -> r.w() * r.h();
        case Triangle t -> 0.5 * t.b() * t.h();
        // no default — compiler verifies exhaustiveness
    };
}
```

#### 6. Guarded Patterns (Java 21+)

Add a `when` guard to a pattern case to refine the match with an extra boolean condition — type check plus predicate in one.

```java
Object obj = getValue();

switch (obj) {
    case Integer i when i > 0 ->
        System.out.println("positive int");
    case Integer i ->
        System.out.println("non-positive int");
    case String s when s.isEmpty() ->
        System.out.println("empty string");
    default ->
        System.out.println("something else");
}
```

---

## Hyprland

When you want to update dotfiles, do:

1. Clone from https://github.com/mylinuxforwork/dotfiles.git
2. `cd dotfiles`
3. `ml4w-dotfiles-installer --install hyprland-dotfiles.dotinst`

Backup is stored in `~/.mydotfiles/backups/com.ml4w.dotfiles/<timeanddate>`

- Waybar themes are in `~/.config/waybar/themes`
- For editing margins, edit `~/.config/waybar/themes/ml4w-glass/style.css`

### Hyprsunset

```bash
# Enable blue-light filter
hyprctl hyprsunset temperature 2500
# Disable blue-light filter
hyprctl hyprsunset identity

# Set gamma to 50%
hyprctl hyprsunset gamma 50
# Increase gamma by 10%
hyprctl hyprsunset gamma +10

# Reset config to current profile
hyprctl hyprsunset reset
# Reset value to current profile
hyprctl hyprsunset reset temperature
hyprctl hyprsunset reset gamma
hyprctl hyprsunset reset identity

# Print current profile
hyprctl hyprsunset profile
```

Reapliciraj nastavitve z:

```bash
systemctl --user restart hyprsunset
```




---

## Java Miscellaneous

- `LinkedHashMap` - preserve insertion order
- `.values()` vrne `Collection`, ki je urejen.

Klici na objektih upoštevajo metode od objekta, ki je njihov resničen tip:

```java
public class Test3 {
    public static void main(String[] args) {
        Object object = new A();
        A a = new A();
        System.out.println(a);
        System.out.println(object);
    }

    public static class A {
        public A() {}

        @Override
        public String toString() {
            return "Using overridden toString()!";
        }
    }
}
```

Result:
```
Using overridden toString()!
Using overridden toString()!
```

---

## Bash

#### Line Count of Source Directory

```bash
find -type f -name "*.java" -not -path "*info*" -exec wc -l {} \+
```

#### Vse instance besede v nekem direktoriju po datotekah

```bash
for i in $(find -type f -name "*.conf"); do cat $i | grep hyprsunset && echo $i; done;
```

- Če želimo podati vse argumente skupaj, na koncu `-exec` uporabimo `\+`
- Če pa vsakega posebaj, pa uporabimo `\;`
- (v vsakem primeru `\` uporabimo, da bash ne poje `+` ali `;`)

#### Jobs

- `ctrl z` - daj ta proces v ozadje
- `bg %1` - zaženi proces 1 v ozadju
- `fg %1` - zaženi proces 1 v ospredju
- `jobs` - prikaži vsa trenutna opravila

#### Fonts

```bash
fc-list : family style | grep JetBrains | sort  # poišče font
pango-view --font="JetBrainsMono Nerd Font 14" --text="Hello World 0123 abc"  # prikaže font
```

#### terminfo

Daj svoj `.terminfo` file v `~/.terminfo`:

```bash
tic ~/.terminfo
```

#### QT

```bash
# Better dark mode support:
export QT_STYLE_OVERRIDE=fusion
# Scaling:
export QT_SCALE_FACTOR=1.5
```

#### sudo -i keep ssh agent
sudo SSH_AUTH_SOCK=$SSH_AUTH_SOCK -i

#### Pretty Terminal App
`weathr`

#### curl get
`curl --request GET --output <file> <url>`

#### json
uporabi jq kot preetyfier:
`jq . file.json | sponge file.json`

#### convert
image to pdf: `magick images* combined.pdf`


#### Wifi passwords
poglej v /etc/NetworkManager/system-connections/

---

## Git

#### PSP sranje:kotlinc -script main.kts
```kotlinc -script main.kts
```

```bash
git remote add origin <ssh>
# rename branch
git branch -m main
git pull --rebase origin main
git push origin main
```

#### Useful Commands

- Delete branch: `git branch -d hotfix`
- Create a branch and switch to it: `git checkout -b jakob`
- Add changes to files git knows about and commit: `git commit -a -m "asd"`
- Abort a merge: `git merge --abort`
- Ignore whitespaces when merging: `git merge -Xignore-space-change whitespace`

#### Restore Files (delete the changes)

```bash
git restore .
```

#### Restore Staged

```bash
git restore --staged .
```

#### Git Files Ordered by Size

```bash
git ls-files | xargs du -sh | sort -rh
```

### Git Diff

![Simple Git diffs](https://i.imgur.com/HV2tVkp.png)

**`git diff`** — Shows the changes between the working directory and the index. This shows what has been changed, but is not staged for a commit.

**`git diff --cached`** — Shows the changes between the index and the HEAD (which is the last commit on this branch). This shows what has been added to the index and staged for a commit.

**`git diff HEAD`** — Shows all the changes between the working directory and HEAD (which includes changes in the index). This shows all the changes since the last commit, whether or not they have been staged for commit or not.

#### Stashing

If you have some work on master, and would like to move it to a new branch:

```bash
git stash
git checkout -b jakob
git stash pop
```

#### Refresh .gitignore
git rm -r --cached .
git add .
git commit -m "asdasd"

- [Branching and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [Advanced merging](https://git-scm.com/book/en/v2/Git-Tools-Advanced-Merging#_advanced_merging)

---

## Noordung

### PF4J

Faking bullshit of dreka. 
Imaš development in deployment mode, ki jih togglas z -Dpf4j.mode=development v VM opcijah.
Glavna razlika je da development gleda za class file tudi v target/classes in ne bere .jar / .zip datotek. 
Glej projekt PF4J_test2 v /home/jakob/Documents/Noordung/PF4J_test2 za delujoč example. 
Verjetno je potem lažje.


### Launch Compiled `.jar`

```bash
/home/jakob/.jdks/openjdk-25/bin/java -XX:+UseZGC -XX:+ZGenerational -Dglass.gtk.uiScale=1.5 -Xmx1G -jar app-labscope-1.0.0.jar
```

### JPEG Shrink File Size Utility

```bash
jpegoptim --size=950k 1000008301.jpg
```

---

## Prev26

`Nodes<>` se pojavi v:

- `Nodes<FullDefn>` - AST root, LetExpr
- `Nodes<ParDefn>` - FunDefn (DefFunDefn in ExtFunDefn)
- `Nodes<Type>` - FunType
- `Nodes<CompDefn>` - RecType (StrType in UniType)
- `Nodes<Expr>` - CallExpr, Exprs

Note to self: Zakaj tip ne sme biti izraz, oziroma zakaj

```
fun main () : int = int, 0
```

ni veljaven program?

#### Bug Testing To Do

- Ce dvakrat isti string definiramo, kakšen je label?
- Ali moj prevajalnik lahko priredi `fun f():int` primernemu seznamu FunType-ov?

### Peter Ustinov

> "I am an optimist, unrepentant and militant. After all, in order not to be a fool, an optimist must know what a sad place the world can be. It is only the pessimist who finds this out anew every day."

---

## Kotlin

### Coroutines

**Multithreading table**

|                | Thread      | Callback           | Coroutine   |
|----------------|-------------|--------------------|-------------|
| Blocks thread  | Y           | N                  | N           |
| Readable code  | Y           | N (callback hell)  | Y           |
| Lightweight    | N (MB each) | Y                  | Y (KB each) |

#### Scope

- `lifecycleScope`
- `viewModelScope`
- `globalScope`

Determines the lifecycle of the coroutine. The coroutine is automatically canceled if the scope is cancelled.

There are 2 ways of launching a coroutine in a given scope:

- `CoroutineScope.launch {}` - does not await the result
- `CoroutineScope.async {}` - returns `Deferred` object, which allows `await()`

You can create a new CoroutineScope with `coroutineScope {}`

#### Dispatcher

- `Dispatchers.Default` - CPU intensive work
- `Dispatchers.IO` - IO-intensive blocking operations
- `Dispatchers.Main` - the UI thread

Set the dispatcher with `withContext {}`, inside of which we can call `launch` or `async` using `this.launch` / `this.async`, since `this` becomes an instance of `CoroutineScope`.

#### Suspend

Compiler creates a state machine. This allows sequentially written code, which is actually non-blocking. Avoids the use of callbacks and the callback hell.

#### How they fit into the model
You have a repository, which has suspend functions in it. In the viewModel, you create wrappers for these functions, which are not suspend. You create a LiveData object, which will (in the future) hold the result of the underlying database call. You immediately return that object, even though it is null. On the UI side, you register a callback on LiveData, which will trigger on change. Thus you avoid callback hell (nested callbacks).



### Coroutines (Claude)

#### The concepts

| Term | What it is |
|------|-----------|
| `CoroutineContext` | The *configuration* of a coroutine — combines a `Dispatcher` + `Job` + error handler. Not something you launch from directly. |
| `CoroutineScope` | A *container* that holds a `CoroutineContext`. You call `.launch {}` on it. When the scope is cancelled, all its children are cancelled. |
| `Dispatcher` | Which thread(s) to run on. `Main` = UI thread, `IO` = thread pool for blocking I/O, `Default` = thread pool for CPU work. |

---

#### Scopes available in a Fragment

```
lifecycleScope                    → tied to the Fragment's own lifecycle (onCreate → onDestroy)
viewLifecycleOwner.lifecycleScope → tied to the Fragment's VIEW lifecycle (onCreateView → onDestroyView)
```

**Always prefer `viewLifecycleOwner.lifecycleScope` in fragments.** The fragment object can outlive its view (e.g. when on the back stack), so `lifecycleScope` can leak work that touches views.

```kotlin
// Good — cancelled when the view is destroyed
viewLifecycleOwner.lifecycleScope.launch {
    val result = withContext(Dispatchers.IO) { repository.getData() }
    binding.textView.text = result // safe, back on Main
}

// Risky in fragments — survives view destruction
lifecycleScope.launch { ... }
```

---

#### `repeatOnLifecycle` — for flows/streams

If you're collecting a `Flow`, wrap it so collection stops when the view is not visible:

```kotlin
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.someFlow.collect { value ->
            binding.textView.text = value
        }
    }
}
```

---

#### Switching threads inside a coroutine

```kotlin
viewLifecycleOwner.lifecycleScope.launch {          // starts on Main
    val data = withContext(Dispatchers.IO) {         // switches to IO
        repository.fetchFromNetwork()                // blocking call — fine here
    }                                                // back to Main
    binding.textView.text = data                    // UI update — fine here
}
```

---

#### Where each scope lives

| Scope | Lives in | Cancelled when |
|-------|----------|----------------|
| `viewLifecycleOwner.lifecycleScope` | Fragment | View destroyed |
| `lifecycleScope` | Fragment | Fragment destroyed |
| `viewModelScope` | ViewModel | ViewModel cleared |
| custom scope in `Application` | App singleton | App process killed |

**Rule of thumb:** push business logic into the ViewModel and use `viewModelScope` there. Only use `viewLifecycleOwner.lifecycleScope` in the fragment for UI-driven triggers (button clicks, one-shot animations, etc.).




### Reified Generics

Allow the use of generic type as it would be a normal type:

```kotlin
inline fun <reified T> TreeNode.findParentOfType(): T? {
    var p = parent
    while (p != null && p !is T) {
        p = p.parent
    }
    return p as T?
}
```

### `object` Keyword

`class` creates a type which we can use to instantiate objects. `object` creates an object (instance) directly. If you use `object` once, this is like a singleton, because you created a single object. If you use it multiple times, you get multiple instances.

Any object you create inside a class will be accessed through the class itself and not the instance:

```kotlin
class Test(val name: String) {
    object Obj {
        val jaja = 5
    }
}
fun main() {
    val test = Test("asd")
    println(Test.Obj.jaja)
}
```

### Classes

We have 2 constructors - primary and secondary, alongside initializer blocks.

**Primary** takes in the parameters and (optionally) stores them as properties:

```kotlin
class Person(val name: String, var age: Int) { /*...*/ }
```

**Initializer block** is for more complex logic, for example validation of data:

```kotlin
class Person(val age: Int) {
    init {
        require(age > 0) { "age must be positive" }
    }
}
```

**Secondary** constructor provides multiple ways to create an object. It must call the primary constructor, either directly or indirectly. The code in `init {}` is executed before any secondary constructor code.

```kotlin
class Person(
    val name: String,
    var age: Int
) {
    init {
        println("Init $name $age")
    }
    // Secondary constructor with direct delegation to the primary constructor
    constructor(name: String) : this(name, 0) {
        println("Constructor 1 - age: $age and name: $name.")
    }
    // Secondary constructor with indirect delegation:
    // this("Bob") -> constructor(name: String) -> primary constructor
    constructor() : this("Bob") {
        println("Constructor 2 - age: $age and name: $name.")
    }
}

val person = Person()
```

Output:
```
Init Bob 0
Constructor 1 - age: 0 and name: Bob.
Constructor 2 - age: 0 and name: Bob.
```

### Kotlin Scripts — `.kts`

No main function required. Run with:

```bash
kotlinc -script main.kts
```

### Property Accessors

Every `val` has the accessor `get()`, and every `var` has accessors `get()` and `set()`. You can create custom ones:

```kotlin
class Point(var x: Int, var y: Int) {
    var coordinates: String
        get() = "$x,$y"
        set(value) {
            val parts = value.split(",")
            x = parts[0].toInt()
            y = parts[1].toInt()
        }
}
```

You can also change visibility:

```kotlin
class BankAccount(initialBalance: Int) {
    var balance: Int = initialBalance
        private set // Only the class can modify the balance
}
```

---

## iperf — TCP Speed Testing

```bash
# Server:
iperf -s
# Client:
iperf -c <server ip>
```

---

## Sentinel Scraper

How to get id and secret:

1. Go to https://dataspace.copernicus.eu/
2. Log in
3. Dashboards → Sentinel Hub
4. User settings
5. OAuth clients

AI enhancer 10m → 1m: [Gamma Earth](https://www.gamma.earth/)

---

## Python Hash of a String

```python
import hashlib

hashlib.md5("hello".encode()).hexdigest()
# or
hashlib.sha256("hello".encode()).hexdigest()
```

---

## Cron

```bash
systemctl status cronie
crontab -e  # edit for current user
crontab -l  # list for current user
```

Pomni: ne uporabljaj relativnih naslovov datotek!

#### Struktura:

```
minuta ura dan_v_mesecu mesec dan_v_tednu
```

**Symbols:**

| Symbol | Description |
|--------|-------------|
| `*`    | Wildcard, specifies every possible time interval |
| `,`    | List multiple values separated by a comma |
| `-`    | Specify a range between two numbers, separated by a hyphen |
| `/`    | Specify a periodicity/frequency using a slash |

**Keywords:**

| Keyword     | Description |
|-------------|-------------|
| `@reboot`   | at startup |
| `@yearly`   | once a year |
| `@annually` | identical to `@yearly` |
| `@monthly`  | once a month |
| `@weekly`   | once a week |
| `@daily`    | once a day |
| `@midnight` | identical to `@daily` |
| `@hourly`   | once an hour |

#### Primeri:

```bash
*/5 9-16 * 1-5,9-12 1-5 ~/bin/i_love_cron.sh  # vsakih 5 min, od 9h do 16h, vse dneve, vse mesece razen poleti, vsak delovnik
@reboot ~/bin/i_love_cron.sh
```

---

## Lombok Annotation Processing

1. Enable it in settings: Build, execution, deployment → Compiler → Annotation Processors → Enable annotation processing
2. Add dependency
3. Add plugin
4. Sync Maven

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>1.18.44</version>
    <scope>provided</scope>
</dependency>
```

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.11.0</version>
            <configuration>
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                        <version>1.18.44</version>
                    </path>
                </annotationProcessorPaths>
            </configuration>
        </plugin>
    </plugins>
</build>
```

---

## Java Resources Access

For a certain module, the files in `src/main/resources/` are accessed through a `Resources` class:

```java
import java.io.IOException;
import java.io.InputStream;
import java.nio.charset.StandardCharsets;

public class Resources {

    // anchor class inside the module — classpath is relative to this
    private static final Class<?> ANCHOR = Resources.class;

    public static InputStream getStream(String path) {
        InputStream is = ANCHOR.getResourceAsStream(path.startsWith("/") ? path : "/" + path);
        if (is == null) throw new RuntimeException("Resource not found: " + path);
        return is;
    }

    public static String getString(String path) {
        try (InputStream is = getStream(path)) {
            return new String(is.readAllBytes(), StandardCharsets.UTF_8);
        } catch (IOException e) {
            throw new RuntimeException("Failed to read resource: " + path, e);
        }
    }
}
```

The folder must be marked as "resources root" in IntelliJ.

---

## Android

### Gradle

#### Libraries

```kotlin
// build.gradle.kts — before:
dependencies {
    implementation("androidx.navigation:navigation-compose:2.9.8")
}
```

Convert to `libs.versions.toml`:

```toml
[versions]
navigation = "2.9.8"

[libraries]
navigation-compose = { group = "androidx.navigation", name = "navigation-compose", version.ref = "navigation" }
```

```kotlin
// build.gradle.kts — after:
dependencies {
    implementation(libs.navigation.compose)
}
```

#### Plugins

```kotlin
// build.gradle.kts — before:
plugins {
    id("androidx.navigation.safeargs.kotlin") version "2.9.8"
}
```

Convert to `libs.versions.toml`:

```toml
[versions]
navigation = "2.9.8"

[plugins]
navigation-safeargs = { group = "androidx.navigation.safeargs.kotlin", version.ref = "navigation" }
```

```kotlin
// build.gradle.kts — after:
plugins {
    alias(libs.plugins.navigation.safeargs)
}
```

### Context, Scope, Application

**Application** = the application singleton class. Extends `Context` and can be used where `Context` is required. For global services, variables, running code right when the application starts.

**Context** = the context to resources, files, databases, services... Could be either activity context or application context (mentioned above).

**Scope** = defines where and how long a coroutine lives. One of the following: `viewModelScope`, `lifecycleScope`, `GlobalScope`.

**Lifecycle** = an object that tracks the activity / fragment's state: CREATED, STARTED, RESUMED, PAUSED... It is encapsulated in `LifecycleOwner`. `ViewModel` uses this object to automatically unsubscribe when the activity / fragment is suspended.

### Room Database

We usually have 4 layers before the UI can use the data:

- **SQLite database** — raw SQL strings, manual cursor parsing, no type safety
- **RoomDatabase** — type-safe queries, compile-time SQL validation, maps rows to Kotlin objects, handles threading
- **Repository** — single access point, hides whether data comes from Room, network, or cache. Without it, the ViewModel would need to know about both Room DAOs and API calls
- **ViewModel** — survives rotation, holds UI state, exposes reactive streams (LiveData)

### `onCreateView()` and `onViewCreated()`

`onViewCreated(View view, Bundle savedInstanceState)` — Called immediately after `onCreateView()` has returned, but before any saved state has been restored into the view. This gives subclasses a chance to initialize themselves once they know their view hierarchy has been completely created. The fragment's view hierarchy is not however attached to its parent at this point.

---

## HTML

```bash
escapehtml $'<your-weird-text>'
```

---

## Proxmox

```bash
apt update
apt upgrade -y
apt install -y unattended-upgrades apt-listchanges vim curl sudo avahi-daemon git
adduser jakob
usermod -aG sudo jakob
echo "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGNuKnpvNQ0R5Ug2tmGo7sTONx792g9EC/Rqqe8UPKUx jakob@delta" > /root/.ssh/authorized_keys
echo "alias la=\"ls -hla\"" >> /home/jakob/.bashrc
systemctl reload sshd
```

#### Rename LXC

```bash
pct set 103 --hostname nginx
```

---

## Networking

Add static IP:

```bash
sudo ip addr add 192.168.10.2/24 dev eth0
```

### resolvectl

```bash
dig <domena.tld> @1.1.1.1
```

Naredi poizvedbo direktno na 1.1.1.1, sicer se prej umeša še resolver. (glej `man resolvectl`)


### GPU → LXC Passthrough Checklist (Jellyfin)

---

#### Phase 1 — Host: Verify GPU and Drivers

```bash
# List all GPUs
lspci | grep -E "VGA|3D|Display"

# Check which driver each card uses
lspci -nnk | grep -A3 -E "VGA|3D|Display"

# List DRI devices and their major:minor numbers
ls -la /dev/dri/

# Map card name to actual GPU
cat /sys/class/drm/card0/device/uevent
cat /sys/class/drm/card1/device/uevent

# Note the major:minor numbers for cgroup config
# output like: crw-rw---- 1 root video 226, 1 ... card1
#                                           ^^^  these numbers
```

---

#### Phase 2 — Host: Configure LXC Container

```bash
# Edit the container config
nano /etc/pve/lxc/<id>.conf
```

Add these lines (adjust `226:1` if your card is card1):

```
lxc.cgroup2.devices.allow: c 226:1 rwm
lxc.cgroup2.devices.allow: c 226:128 rwm
lxc.mount.entry: /dev/dri dev/dri none bind,optional,create=dir
```

```bash
# Restart container to apply
pct restart <id>
```

---

#### Phase 3 — Container: Verify Device is Visible

```bash
# Enter container
pct enter <id>

# Check DRI devices appeared
ls -la /dev/dri/

# Confirm it's the right card
lspci | grep -E "VGA|3D|Display"

# Check which driver is loaded
cat /sys/class/drm/card1/device/uevent
```

---

#### Phase 4 — Container: Permissions

```bash
# Check groups on the device
ls -la /dev/dri/

# Add your app user to video and render groups
usermod -aG video,render jellyfin

# Verify
groups jellyfin
```

---

#### Phase 5 — Container: Test Hardware Acceleration

```bash
# Install test tools
apt install -y vainfo mesa-utils

# Test VAAPI (Intel/AMD, or NVIDIA via nouveau)
vainfo

# Test OpenGL
glxinfo | grep "OpenGL renderer"

# For NVIDIA specifically
nvidia-smi   # only works if nvidia drivers installed in container
```

Healthy `vainfo` output looks like:

```
vainfo: VA-API version: 1.x
vainfo: Driver version: Intel iHD driver
VAProfileH264Main: VAEntrypointVLD
VAProfileH264Main: VAEntrypointEncSlice
...
```

---

#### Phase 6 — Jellyfin Config

Go to **Dashboard → Playback → Transcoding** and set:

| Setting | Value |
|---|---|
| Hardware Acceleration | `Video Acceleration API (VAAPI)` |
| VA-API Device | `/dev/dri/renderD128` |
| Enable H.264 | ✅ |
| Enable H.265/HEVC | ✅ (if supported) |

```bash
# Restart Jellyfin after config change
systemctl restart jellyfin
```

---

#### Phase 7 — Verify Transcoding Works

```bash
# Watch Jellyfin logs while playing a video
journalctl -u jellyfin -f | grep -i transcode

# Watch GPU usage on HOST (not container)
watch -n1 cat /sys/class/drm/card1/device/gpu_busy_percent

# Or install nvtop on host
nvtop
```

---

#### Quick Status Checks

Run these anytime to verify the current state.

##### On the Host

```bash
lspci -nnk | grep -A3 -E "VGA|3D"          # driver in use per card
ls -la /dev/dri/                             # available DRI devices
cat /etc/pve/lxc/<id>.conf | grep lxc       # container passthrough config
```

##### In the Container

```bash
ls -la /dev/dri/                             # devices visible inside
groups jellyfin                              # correct groups?
systemctl status jellyfin                    # service running?
vainfo                                       # VAAPI working?
```

---



## Useful Websites

- Free markdown blog site publisher: https://nonogra.ph/

---

## Python

#### python Path
```python
from pathlib import Path

# Create paths
p = Path("/home/jakob/project")
p = Path("relative/path")

# Join with /
p = Path("/home/jakob") / "project" / "data" / "file.csv"

# From file's location (most useful in scripts)
p = Path(__file__).parent / "data" / "file.csv"

# Create directory
p.mkdir(parents=True, exist_ok=True)

# Common operations
p.exists()
p.stem        # "file" (no extension)
p.suffix      # ".csv"
p.parent      # "/home/jakob/project/data"
str(p)        # convert to string when needed
```

Python working directories:

```python
import sys
print(sys.path)
```

Add the project root to python path:

```bash
uv run --directory . <script-name>
```

Ce to ne dela, poskusi še `PYTHONPATH=.`

```bash
uv python pin 3.11  # zamenjaj python verzijo
```

#### uv torch pyproject.toml

```toml
[project]
name = "diplomska"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
requires-python = ">=3.11"
dependencies = [
    "kaggle>=1.7.4.5",
    "matplotlib>=3.10.9",
    "rectified-flow",
    "torch",
]

[tool.uv.sources]
torch = { index = "pytorch-cu126" }
torchvision = { index = "pytorch-cu126" }

[[tool.uv.index]]
name = "pytorch-cu126"
url = "https://download.pytorch.org/whl/cu126"
explicit = true
```

---

## Octave

### Plotting

Lastnosti aks morajo biti nastavljene po klicanju plota:

```octave
plot(points(1, :), points(2, :))
axis("equal");
```

Hold on pa mora biti med klicoma:

```octave
surf(grid);
hold on;
scatter3(R, C, norm(c(R .* 4.*pi./n) - c2(C .* 3.*pi./n), "rows"))
```

Za 3D plotting na koncu uporabi:

```octave
axis("vis3d");
rotate3d on;
```

Install packages:

```bash
pkg install -forge <pkg_name>
```

#### `ndgrid` and `meshgrid`

Vedno uporabi `ndgrid`!

```
octave:35> [X, Y] = ndgrid([2, 3, 4], [5, 6, 7])
X =
   2   2   2
   3   3   3
   4   4   4

Y =
   5   6   7
   5   6   7
   5   6   7
```

`meshgrid` je ravno obratno:

```
octave:36> [X, Y] = meshgrid([2, 3, 4], [5, 6, 7])
X =
   2   3   4
   2   3   4
   2   3   4

Y =
   5   5   5
   6   6   6
   7   7   7
```

## Claude


#### Kontekst
- /compact - rocno pozeni prej
- /clear - pocisti kontekst
- /statusbar
- Ne pozabi /init redno!
- Povezi CLAUDE.md v ostale datoteke, da ga ohranjas majhnega (kontekst!)
- namesto MCP serverja uporabi samo API request, ki ga potrebujes (shrani na kontekstu)
- context7 MCP server - documentation
#### Ukazi
- /hooks - notification ko konca z delom
- /rewind - kot ctrl + z
- /loop - periodicni taski
- claude remote-control - kontroliranje s telefonom
- ultrathink - za kompleksne probleme
- predpona ! za bash komande

#### Configuration
- .claude/skills -> napisi markdown datoteke za dolocene taske,
aktiviraj z /<ime_skila>
- .claude/setttings.json -> 
  {
    "permissions": {
        "allow": ["Bash(git status)", ...],
        "deny": ["Bash(rm -rf)", ...]
    }
  }

#### Plan dela
- Plan mode - na zacetku, za zbiranje konteksta in info
- dokler ni 95% preprican, naj sprasuje in planira
- Vkodiraj self-check v agentic loop rocno - po vsaki fazi naj preveri uspesnost prejsnje

#### Paraleliziranje
- Povej, da naj taske dela na agentih. Manj zahtevne stvari Haiku, bolj zahtevne Opus.
- Branje masivnih datotek Haiku, ki naredi povzetek za Opus
- --worktree - naredi nov git branch, na katerem agent dela. Ko agenti koncajo, lahko mergas njihovo delo.


## RISC-V
[registri](https://msyksphinz-self.github.io/riscv-isadoc/html/regs.html)
[instrukcije](https://en.wikipedia.org/wiki/RISC-V_instruction_listings)
[syscalls how to](https://github.com/scotws/RISC-V-tests/blob/master/docs/riscv_howto_syscalls.md)
[syscalls list](https://gist.github.com/Evensgn/7141da9155fa8cb8be12ebe50ff757c0)


## UOZP

Kako narediti odvajanje? 
imamo operacijo na self in other, ki vrne out. Potem izracunamo:
d out / d self, d out / d other. 
Potem naredimo:
self.grad += (d out / d self ) * out.grad
other.grad += (d out / d other) * out.grad



### Wayland kopiranje
wl-copy - pipe text in to copy it
echo "jakob" | wl-copy


### Multithreading

Mutex lock and spinlock:
1. Mutex [cppreference](https://cppreference.com/cpp/thread/mutex)
- lock
	locks the mutex, blocks if the mutex is not available
(public member function)
- try_lock
	tries to lock the mutex, returns if the mutex is not available
(public member function)
- unlock
	unlocks the mutex
(public member function)


2. Spinlock
Very similar, but faster if done right. If the expected time for waiting is very low, use the spinlock. It will check the state of the lock in a loop, thus never going to sleep, but consuming cpu cycles.



#### Python
[clanek](https://blog.jetbrains.com/pycharm/2025/07/faster-python-unlocking-the-python-global-interpreter-lock/)
GIL = global interpreter lock
Samo en thread lahko interpretira bytekodo naenkrat. Ni paralelizma direkt.
Threadi pa so še vedno smiselni, ker med tem ko čakaš na IO, lahko spustiš GIL
Ali pa imaš več interpreterjev naekrat prižganih (multithreading lib)

#### Time and date

ISO standard diktira:

"YYYY-MM-DDThh:mm:ss.sss+hh:mm"

- T je dejanski T, ki loči datum in uro.
- .sss so mikrosekunde, ki jih lahko izpustiš
- Zamik v Sloveniji je pol leta +01:00, pol leta +02:00. Da bi iz tega dobili UTC,
- potem je potrebno odšteti 1h / 2h od tega časa.
- Namesto zamika se lahko zapiše Z (zero offset)


#### Create GIF

`magick pravokotnik/*.png -resize 45% -delay 100 -loop 0 pravokotnik/koraki.gif`