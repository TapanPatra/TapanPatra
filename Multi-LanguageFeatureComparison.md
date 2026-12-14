# Software Engineering – Multi-Language Feature Comparison

**Languages:** C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash

**Purpose:** A practical reference for developers working across programming and scripting languages. Understand equivalent features, syntax differences, capabilities, and implementation approaches.

---

# 1. Variables and Data Types

Variables store data. Programming languages provide different mechanisms for declaring variables and defining their types.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Integer | `int age = 30;` | `int age = 30;` | `age = 30` | `let age = 30;` | `let age: number = 30;` | `$age = 30` (`[int]$age`) | `age=30` (string; arithmetic with `((age + 1))`) |
| Decimal | `double salary = 50000.5;` | `double salary = 50000.5;` | `salary = 50000.5` | `let salary = 50000.5;` | `let salary: number = 50000.5;` | `[double]$salary = 50000.5` | `salary=50000.5` (string; use `awk` for arithmetic) |
| String | `string name = "John";` | `String name = "John";` | `name = "John"` | `let name = "John";` | `let name: string = "John";` | `$name = "John"` | `name="John"` |
| Boolean | `bool active = true;` | `boolean active = true;` | `active = True` | `let active = true;` | `let active: boolean = true;` | `[bool]$active = $true` | `active=true` (convention; test with `[[ ... ]]`) |
| Character | `char grade = 'A';` | `char grade = 'A';` | `grade = 'A'` | `let grade = 'A';` | `let grade: string = 'A';` | `[char]$grade = 'A'` | `grade='A'` (one-character string) |
| Null | `string? name = null;` | `String name = null;` | `name = None` | `let name = null;` | `let name: string \| null = null;` | `$name = $null` | `name=''` (empty string; unset variables are distinct) |
| Constant | `const int MAX = 100;` | `final int MAX = 100;` | `MAX = 100` (convention) | `const MAX = 100;` | `const MAX: number = 100;` | `Set-Variable -Name MAX -Value 100 -Option Constant` | `readonly MAX=100` |
| Type Inference | `var age = 30;` | `var age = 30;` | Automatic | `let age = 30;` | `let age = 30;` | `$age = 30` (inferred as `Int32`) | No declared types; values are strings |
| Dynamic Type | `dynamic value = 10;` | No direct equivalent | `value = 10` | Dynamic by default | `let value: any = 10;` | `$value = 10` (object-typed variable) | No declared types; variables are untyped |

# 2. Operators and Expressions

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Addition | `a + b` | `a + b` | `a + b` | `a + b` | `a + b` | `$a + $b` | `$((a + b))` |
| Subtraction | `a - b` | `a - b` | `a - b` | `a - b` | `a - b` | `$a - $b` | `$((a - b))` |
| Multiplication | `a * b` | `a * b` | `a * b` | `a * b` | `a * b` | `$a * $b` | `$((a * b))` |
| Division | `a / b` | `a / b` | `a / b` | `a / b` | `a / b` | `$a / $b` | `$((a / b))` (integer) |
| Modulus | `a % b` | `a % b` | `a % b` | `a % b` | `a % b` | `$a % $b` | `$((a % b))` |
| Equality | `a == b` | `a == b` | `a == b` | `a === b` | `a === b` | `$a -eq $b` | `[[ $a == "$b" ]]` |
| Not Equal | `a != b` | `a != b` | `a != b` | `a !== b` | `a !== b` | `$a -ne $b` | `[[ $a != "$b" ]]` |
| Logical AND | `a && b` | `a && b` | `a and b` | `a && b` | `a && b` | `$a -and $b` | `[[ condition1 && condition2 ]]` |
| Logical OR | `a \|\| b` | `a \|\| b` | `a or b` | `a \|\| b` | `a \|\| b` | `$a -or $b` | `[[ condition1 \|\| condition2 ]]` |
| Null Coalescing | `a ?? b` | `a != null ? a : b` | `a if a is not None else b` | `a ?? b` | `a ?? b` | `$a ?? $b` (7.0+) | `${a:-b}` (unset or empty) |
| Ternary | `a ? b : c` | `a ? b : c` | `b if a else c` | `a ? b : c` | `a ? b : c` | `$condition ? $b : $c` (7.0+) | `$(if condition; then echo "$b"; else echo "$c"; fi)` |

# 3. Conditional Statements

Conditional statements execute code based on conditions.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| If | `if (age > 18) { }` | `if (age > 18) { }` | `if age > 18:` | `if (age > 18) { }` | `if (age > 18) { }` | `if ($age -gt 18) { }` | `if (( age > 18 )); then ...; fi` |
| Else If | `else if (age < 18)` | `else if (age < 18)` | `elif age < 18:` | `else if (age < 18)` | `else if (age < 18)` | `elseif ($age -lt 18) { }` | `elif (( age < 18 )); then ...` |
| Else | `else { }` | `else { }` | `else:` | `else { }` | `else { }` | `else { }` | `else ... fi` |
| Switch | `switch (value)` | `switch (value)` | `match value:` (3.10+) | `switch (value)` | `switch (value)` | `switch ($value) { ... }` | `case "$value" in ... esac` |
| Pattern Matching | `value is string s` | `value instanceof String` | `isinstance(value, str)` | `typeof value === "string"` | `typeof value === "string"` | `$value -is [string]` | `[[ $value =~ pattern ]]` |

### Example – Check Employee Eligibility

**C#**
```csharp
if (employee.Age >= 18)
    Console.WriteLine("Eligible");
else
    Console.WriteLine("Not Eligible");
```

**Java**
```java
if (employee.getAge() >= 18) {
    System.out.println("Eligible");
} else {
    System.out.println("Not Eligible");
}
```

**Python**
```python
if employee.age >= 18:
    print("Eligible")
else:
    print("Not Eligible")
```

**JavaScript**
```javascript
if (employee.age >= 18) {
    console.log("Eligible");
} else {
    console.log("Not Eligible");
}
```

**TypeScript**
```typescript
if (employee.age >= 18) {
    console.log("Eligible");
} else {
    console.log("Not Eligible");
}
```

**PowerShell**
```powershell
if ($employee.Age -ge 18) {
    Write-Output "Eligible"
} else {
    Write-Output "Not Eligible"
}
```

**Bash**
```bash
if (( employee_age >= 18 )); then
    printf '%s\n' "Eligible"
else
    printf '%s\n' "Not Eligible"
fi
```

# 4. Loops and Iteration

Loops execute code repeatedly.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| For Loop | `for (int i=0; i<5; i++)` | `for (int i=0; i<5; i++)` | `for i in range(5):` | `for (let i=0; i<5; i++)` | `for (let i=0; i<5; i++)` | `for ($i = 0; $i -lt 5; $i++)` | `for ((i=0; i<5; i++)); do ...; done` |
| While | `while (i < 5)` | `while (i < 5)` | `while i < 5:` | `while (i < 5)` | `while (i < 5)` | `while ($i -lt 5) { }` | `while (( i < 5 )); do ...; done` |
| Do While | `do { } while (i < 5);` | `do { } while (i < 5);` | No native equivalent | `do { } while (i < 5);` | `do { } while (i < 5);` | `do { } while ($i -lt 5)` | `until (( i >= 5 )); do ...; done` |
| For Each | `foreach (var x in items)` | `for (var x : items)` | `for x in items:` | `for (const x of items)` | `for (const x of items)` | `foreach ($x in $items) { }` | `for x in "${items[@]}"; do ...; done` |
| Break | `break;` | `break;` | `break` | `break;` | `break;` | `break` | `break` |
| Continue | `continue;` | `continue;` | `continue` | `continue;` | `continue;` | `continue` | `continue` |

### Example – Iterate Employees

**C#**
```csharp
foreach (var employee in employees)
{
    Console.WriteLine(employee.Name);
}
```

**Java**
```java
for (Employee employee : employees) {
    System.out.println(employee.getName());
}
```

**Python**
```python
for employee in employees:
    print(employee.name)
```

**JavaScript**
```javascript
for (const employee of employees) {
    console.log(employee.name);
}
```

**TypeScript**
```typescript
for (const employee of employees) {
    console.log(employee.name);
}
```

**PowerShell**
```powershell
foreach ($employee in $employees) {
    Write-Output $employee.Name
}
```

**Bash**
```bash
for employee in "${employees[@]}"; do
    printf '%s\n' "$employee"
done
```

# 5. Functions and Methods

Functions are reusable blocks of code. Methods are functions associated with classes or objects.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Function Declaration | `void Display() { }` | `void display() { }` | `def display():` | `function display() { }` | `function display(): void { }` | `function Display { }` | `display() { ...; }` |
| Parameters | `int Add(int a, int b)` | `int add(int a, int b)` | `def add(a, b):` | `function add(a, b)` | `function add(a: number, b: number): number` | `param($a, $b)` | `local a=$1; local b=$2` |
| Return Value | `return result;` | `return result;` | `return result` | `return result;` | `return result;` | `return $result` (pipeline output) | `printf '%s' "$result"` (stdout) |
| Optional Parameter | `int Add(int a, int b=10)` | Method Overloading | `def add(a, b=10):` | `function add(a, b=10)` | `function add(a: number, b=10)` | `param($a, $b = 10)` | `local b="${2:-10}"` |
| Named Arguments | `Add(a: 10, b: 20)` | No native equivalent | `add(a=10, b=20)` | No native equivalent | No native equivalent | `Add -a 10 -b 20` | No native equivalent; use flags/options |
| Variable Arguments | `params int[] values` | `int... values` | `*args` | `...args` | `...args: number[]` | `param([int[]]$Values)` | `"$@"` |
| Lambda | `(x) => x * 2` | `x -> x * 2` | `lambda x: x * 2` | `x => x * 2` | `x => x * 2` | `{ param($x) $x * 2 }` | No native lambda syntax |
| Anonymous Function | `delegate { }` | Lambda expression | `lambda` | `function() { }` | `function() { }` | `{ ... }` (script block) | No native anonymous function |

### Example – Calculate Salary Bonus

**C#**
```csharp
public double CalculateBonus(double salary)
{
    return salary * 0.10;
}

Func<double, double> bonus = salary => salary * 0.10;
```

**Java**
```java
public double calculateBonus(double salary) {
    return salary * 0.10;
}

Function<Double, Double> bonus =
    salary -> salary * 0.10;
```

**Python**
```python
def calculate_bonus(salary: float) -> float:
    return salary * 0.10

bonus = lambda salary: salary * 0.10
```

**JavaScript**
```javascript
function calculateBonus(salary) {
    return salary * 0.10;
}

const bonus = salary => salary * 0.10;
```

**TypeScript**
```typescript
function calculateBonus(salary: number): number {
    return salary * 0.10;
}

const bonus = (salary: number): number =>
    salary * 0.10;
```

**PowerShell**
```powershell
function Get-Bonus {
    param([double]$Salary)
    return $Salary * 0.10
}

$bonus = { param($salary) $salary * 0.10 }
Get-Bonus -Salary 50000
```

**Bash**
```bash
calculate_bonus() {
    local salary=$1
    awk -v salary="$salary" 'BEGIN { printf "%.2f\n", salary * 0.10 }'
}

calculate_bonus 50000
```

# 6. Classes and Objects

A class is a blueprint for creating objects. An object is an instance of a class.

### Feature Comparison

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Class | `class Employee { }` | `class Employee { }` | `class Employee:` | `class Employee { }` | `class Employee { }` | `class Employee { }` (5+) | No native class |
| Constructor | `Employee() { }` | `Employee() { }` | `def __init__(self):` | `constructor() { }` | `constructor() { }` | `Employee() { }` | No native constructor |
| Object Creation | `new Employee()` | `new Employee()` | `Employee()` | `new Employee()` | `new Employee()` | `[Employee]::new()` | No native objects |
| Instance Property | `public int Id { get; set; }` | `private int id;` | `self.id = id` | `this.id = id` | `public id: number` | `[int]$Id` | Variables / associative-array fields |
| Instance Method | `void Display() { }` | `void display() { }` | `def display(self):` | `display() { }` | `display(): void { }` | `[void] Display() { }` | Functions |
| Static Method | `static void Show()` | `static void show()` | `@staticmethod` | `static show()` | `static show()` | `static [void] Show() { }` | Functions |
| Property Getter | `get { return id; }` | `getId()` | `@property` | `get id()` | `get id()` | Auto-properties; no custom accessor syntax | No native property accessor |
| Property Setter | `set { id = value; }` | `setId(int id)` | `@id.setter` | `set id(value)` | `set id(value)` | Auto-properties; no custom accessor syntax | No native property accessor |

### Employee Class – Complete Example

**C#**
```csharp
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Department { get; set; }
    public double Salary { get; set; }

    public Employee(int id, string name,
        string department, double salary)
    {
        Id = id;
        Name = name;
        Department = department;
        Salary = salary;
    }

    public void DisplayDetails()
    {
        Console.WriteLine(
            $"{Id} - {Name} - {Department} - {Salary}");
    }
}

var emp = new Employee(1, "John", "IT", 50000);
emp.DisplayDetails();
```

**Java**
```java
public class Employee {
    private int id;
    private String name;
    private String department;
    private double salary;

    public Employee(int id, String name,
            String department, double salary) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.salary = salary;
    }

    public void displayDetails() {
        System.out.println(id + " - " + name
            + " - " + department + " - " + salary);
    }
}

Employee emp = new Employee(1, "John", "IT", 50000);
emp.displayDetails();
```

**Python**
```python
class Employee:
    def __init__(self, id, name, department, salary):
        self.id = id
        self.name = name
        self.department = department
        self.salary = salary

    def display_details(self):
        print(
            f"{self.id} - {self.name} - "
            f"{self.department} - {self.salary}"
        )

emp = Employee(1, "John", "IT", 50000)
emp.display_details()
```

**JavaScript**
```javascript
class Employee {
    constructor(id, name, department, salary) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.salary = salary;
    }

    displayDetails() {
        console.log(
            `${this.id} - ${this.name} - ` +
            `${this.department} - ${this.salary}`
        );
    }
}

const emp = new Employee(1, "John", "IT", 50000);
emp.displayDetails();
```

**TypeScript**
```typescript
class Employee {
    constructor(
        public id: number,
        public name: string,
        public department: string,
        public salary: number
    ) {}

    displayDetails(): void {
        console.log(
            `${this.id} - ${this.name} - ` +
            `${this.department} - ${this.salary}`
        );
    }
}

const emp = new Employee(1, "John", "IT", 50000);
emp.displayDetails();
```

**PowerShell**
```powershell
class Employee {
    [int]$Id
    [string]$Name
    [string]$Department
    [double]$Salary

    Employee([int]$id, [string]$name, [string]$department, [double]$salary) {
        $this.Id = $id
        $this.Name = $name
        $this.Department = $department
        $this.Salary = $salary
    }

    [void] DisplayDetails() {
        Write-Output "$($this.Id) - $($this.Name) - $($this.Department) - $($this.Salary)"
    }
}

$emp = [Employee]::new(1, "John", "IT", 50000)
$emp.DisplayDetails()
```

**Bash**
```bash
employee_id=1
employee_name="John"
employee_department="IT"
employee_salary=50000

display_employee() {
    printf '%s - %s - %s - %s\n' \
        "$employee_id" "$employee_name" \
        "$employee_department" "$employee_salary"
}

display_employee
```

# 7. Object-Oriented Programming (OOP)

The four fundamental OOP principles are Encapsulation, Inheritance, Polymorphism and Abstraction.

## 7.1 Encapsulation

Encapsulation hides internal data and provides controlled access through methods or properties.

| Language | Example |
|---|---|
| C# | `private double salary;` |
| Java | `private double salary;` |
| Python | `self.__salary = salary` |
| JavaScript | `#salary;` |
| TypeScript | `private salary: number;` |
| PowerShell | `hidden [double]$Salary` (not a security boundary) |
| Bash | No native encapsulation; use function-local variables |

**C#**
```csharp
public class Employee
{
    private double salary;

    public double Salary
    {
        get { return salary; }
        set
        {
            if (value >= 0)
                salary = value;
        }
    }
}
```

**Java**
```java
public class Employee {
    private double salary;

    public double getSalary() {
        return salary;
    }

    public void setSalary(double salary) {
        if (salary >= 0)
            this.salary = salary;
    }
}
```

**Python**
```python
class Employee:
    def __init__(self, salary):
        self.__salary = salary

    @property
    def salary(self):
        return self.__salary

    @salary.setter
    def salary(self, value):
        if value >= 0:
            self.__salary = value
```

**JavaScript**
```javascript
class Employee {
    #salary;

    constructor(salary) {
        this.#salary = salary;
    }

    get salary() {
        return this.#salary;
    }

    set salary(value) {
        if (value >= 0)
            this.#salary = value;
    }
}
```

**TypeScript**
```typescript
class Employee {
    private salary: number;

    constructor(salary: number) {
        this.salary = salary;
    }

    getSalary(): number {
        return this.salary;
    }

    setSalary(value: number): void {
        if (value >= 0)
            this.salary = value;
    }
}
```

**PowerShell**
```powershell
class Employee {
    hidden [double]$Salary

    Employee([double]$salary) {
        if ($salary -lt 0) { throw "Salary cannot be negative" }
        $this.Salary = $salary
    }

    [double] GetSalary() { return $this.Salary }
}
```

**Bash**
```bash
# Bash has no object privacy; keep state local to a function where possible.
get_salary() {
    local salary=$1
    printf '%s\n' "$salary"
}
```

## 7.2 Inheritance

Inheritance allows one class to reuse or extend another class.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Inheritance | `class Manager : Employee` | `class Manager extends Employee` | `class Manager(Employee):` | `class Manager extends Employee` | `class Manager extends Employee` | `class Manager : Employee` | No native class inheritance |
| Base Constructor | `base()` | `super()` | `super().__init__()` | `super()` | `super()` | `base()` | No native class constructor |
| Override | `override` | `@Override` | Method redefinition | Method redefinition | `override` | Method redefinition | Function replacement / dispatch |
| Sealed / Final | `sealed` | `final` | No native equivalent | No native equivalent | No native equivalent | No native equivalent | No native equivalent |

**C#**
```csharp
public class Manager : Employee
{
    public string Team { get; set; }

    public Manager(int id, string name,
        string department, double salary, string team)
        : base(id, name, department, salary)
    {
        Team = team;
    }
}
```

**Java**
```java
public class Manager extends Employee {
    private String team;

    public Manager(int id, String name,
            String department, double salary, String team) {
        super(id, name, department, salary);
        this.team = team;
    }
}
```

**Python**
```python
class Manager(Employee):
    def __init__(self, id, name, department, salary, team):
        super().__init__(id, name, department, salary)
        self.team = team
```

**JavaScript**
```javascript
class Manager extends Employee {
    constructor(id, name, department, salary, team) {
        super(id, name, department, salary);
        this.team = team;
    }
}
```

**TypeScript**
```typescript
class Manager extends Employee {
    constructor(
        id: number,
        name: string,
        department: string,
        salary: number,
        public team: string
    ) {
        super(id, name, department, salary);
    }
}
```

**PowerShell**
```powershell
class Manager : Employee {
    [string]$Team

    Manager([int]$id, [string]$name, [string]$department, [double]$salary, [string]$team)
        : base($id, $name, $department, $salary) {
        $this.Team = $team
    }
}
```

**Bash**
```bash
# Bash has no class inheritance; compose reusable functions instead.
manager_display() {
    local name=$1
    local team=$2
    printf '%s manages %s\n' "$name" "$team"
}

manager_display "Alex" "Platform"
```

## 7.3 Polymorphism

Polymorphism allows different classes to implement the same method differently.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Method Overloading | Supported | Supported | No native method overloading | No native method overloading | No native method overloading | No native method overloading | No native method overloading |
| Method Overriding | `override` | `@Override` | Method redefinition | Method redefinition | `override` | Method redefinition | Function replacement / dispatch |
| Runtime Polymorphism | Virtual methods | Overridable instance methods | Dynamic dispatch | Dynamic dispatch | Dynamic dispatch | Overridable class methods | Function dispatch by condition |
| Operator Overloading | Supported | Not generally supported | Supported | Not supported | Not supported | Not supported | Not supported |

**Example – Method Overriding**

```csharp
// C#
public class Employee
{
    public virtual void Work()
    {
        Console.WriteLine("Employee working");
    }
}

public class Manager : Employee
{
    public override void Work()
    {
        Console.WriteLine("Manager managing team");
    }
}
```

```java
// Java
class Employee {
    public void work() {
        System.out.println("Employee working");
    }
}

class Manager extends Employee {
    @Override
    public void work() {
        System.out.println("Manager managing team");
    }
}
```

```python
# Python
class Employee:
    def work(self):
        print("Employee working")

class Manager(Employee):
    def work(self):
        print("Manager managing team")
```

```javascript
// JavaScript
class Employee {
    work() {
        console.log("Employee working");
    }
}

class Manager extends Employee {
    work() {
        console.log("Manager managing team");
    }
}
```

```typescript
// TypeScript
class Employee {
    work(): void {
        console.log("Employee working");
    }
}

class Manager extends Employee {
    override work(): void {
        console.log("Manager managing team");
    }
}
```

```powershell
# PowerShell
class Employee {
    [string] Work() { return "Employee working" }
}

class Manager : Employee {
    [string] Work() { return "Manager managing team" }
}

([Manager]::new()).Work()
```

```bash
# Bash: emulate dispatch with a function and an explicit type/tag.
work() {
    case "$1" in
        employee) printf '%s\n' "Employee working" ;;
        manager) printf '%s\n' "Manager managing team" ;;
    esac
}

work manager
```

## 7.4 Abstraction

Abstraction exposes essential functionality while hiding implementation details.

| Language | Implementation |
|---|---|
| C# | `abstract class Employee` |
| Java | `abstract class Employee` |
| Python | `ABC` and `@abstractmethod` |
| JavaScript | No native abstract class enforcement |
| TypeScript | `abstract class Employee` |
| PowerShell | No native abstract class enforcement |
| Bash | No native abstract classes |

**C#**
```csharp
public abstract class Employee
{
    public abstract void CalculateSalary();

    public void Display()
    {
        Console.WriteLine("Employee Details");
    }
}
```

**Java**
```java
abstract class Employee {
    public abstract void calculateSalary();

    public void display() {
        System.out.println("Employee Details");
    }
}
```

**Python**
```python
from abc import ABC, abstractmethod

class Employee(ABC):
    @abstractmethod
    def calculate_salary(self):
        pass

    def display(self):
        print("Employee Details")
```

**JavaScript**
```javascript
class Employee {
    calculateSalary() {
        throw new Error("Must be implemented");
    }

    display() {
        console.log("Employee Details");
    }
}
```

**TypeScript**
```typescript
abstract class Employee {
    abstract calculateSalary(): number;

    display(): void {
        console.log("Employee Details");
    }
}
```

**PowerShell**
```powershell
class Employee {
    [double] CalculateSalary() {
        throw "Derived classes must implement CalculateSalary"
    }
    [void] Display() { Write-Output "Employee Details" }
}
```

**Bash**
```bash
# Bash has no abstract classes; enforce the contract explicitly.
calculate_salary() {
    printf '%s\n' "calculate_salary must be implemented" >&2
    return 1
}
```

# 8. Interfaces and Contracts

An interface defines a contract that implementing classes must satisfy.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Interface | `interface IRepository` | `interface IRepository` | `Protocol` | No native interface | `interface IRepository` | Can implement .NET interfaces; no interface declaration syntax | No native interfaces |
| Implementation | `: IRepository` | `implements IRepository` | Structural typing | Duck typing | `implements IRepository` | Can implement available .NET interfaces | Functions / command conventions |
| Multiple Interfaces | Supported | Supported | Multiple Protocol inheritance | No native interface | Supported | Supported for .NET interfaces | No native interfaces |
| Default Implementation | Default interface methods | Default interface methods | Concrete Protocol methods | Class methods | Interface default methods are not supported | Class methods | Functions |
| Interface Inheritance | Supported | Supported | Protocol inheritance | No native interface | Supported | .NET interface inheritance | No native interfaces |

**C#**
```csharp
public interface IRepository<T>
{
    void Add(T item);
    T Get(int id);
}

public class EmployeeRepository : IRepository<Employee>
{
    public void Add(Employee item) { }

    public Employee Get(int id)
    {
        return null;
    }
}
```

**Java**
```java
interface Repository<T> {
    void add(T item);
    T get(int id);
}

class EmployeeRepository implements Repository<Employee> {
    public void add(Employee item) { }

    public Employee get(int id) {
        return null;
    }
}
```

**Python**
```python
from typing import Protocol, TypeVar

T = TypeVar("T")

class Repository(Protocol[T]):
    def add(self, item: T) -> None:
        ...

    def get(self, id: int) -> T:
        ...
```

**JavaScript**
```javascript
class EmployeeRepository {
    add(item) {
        // Save employee
    }

    get(id) {
        // Retrieve employee
    }
}
```

**TypeScript**
```typescript
interface Repository<T> {
    add(item: T): void;
    get(id: number): T;
}

class EmployeeRepository implements Repository<Employee> {
    add(item: Employee): void { }

    get(id: number): Employee {
        return new Employee(id, "John", "IT", 50000);
    }
}
```

**PowerShell**
```powershell
class EmployeeRepository : System.IDisposable {
    [void] Dispose() {
        # Release resources here.
    }
}
```

**Bash**
```bash
# Bash has no interface system; callers rely on agreed function names.
repository_add() { :; }
repository_get() {
    local id=$1
    printf 'Lookup employee %s\n' "$id"
}
```

# 9. Generics

Generics allow reusable, type-safe classes, interfaces and methods.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Generic Class | `class Repository<T>` | `class Repository<T>` | `class Repository[T]` (3.12+) | No native generics | `class Repository<T>` | .NET generic types; no generic class declaration | No native generics |
| Generic Method | `T Get<T>(T value)` | `<T> T get(T value)` | `def get[T](value: T)` (3.12+) | No native generics | `get<T>(value: T): T` | .NET generic methods can be invoked | No native generics |
| Generic Interface | `IRepository<T>` | `Repository<T>` | `Protocol[T]` | No native generics | `Repository<T>` | Can implement .NET generic interfaces | No native generics |
| Generic Constraints | `where T : Employee` | `<T extends Employee>` | `TypeVar(bound=Employee)` | No native constraints | `T extends Employee` | .NET generic constraints | No native constraints |
| Multiple Parameters | `Pair<T,U>` | `Pair<T,U>` | `Pair[T,U]` | No native generics | `Pair<T,U>` | .NET generic types support multiple parameters | No native generics |
| Generic Collection | `List<T>` | `List<T>` | `list[T]` | `Array` | `Array<T>` | `[System.Collections.Generic.List[T]]` | Indexed / associative arrays |

### Generic Repository Example

**C#**
```csharp
public class Repository<T>
{
    private List<T> items = new();

    public void Add(T item)
    {
        items.Add(item);
    }

    public T Get(int index)
    {
        return items[index];
    }

    public List<T> GetAll()
    {
        return items;
    }
}

var employees = new Repository<Employee>();
employees.Add(new Employee(1, "John", "IT", 50000));
```

**Java**
```java
class Repository<T> {
    private List<T> items = new ArrayList<>();

    public void add(T item) {
        items.add(item);
    }

    public T get(int index) {
        return items.get(index);
    }

    public List<T> getAll() {
        return items;
    }
}

Repository<Employee> employees = new Repository<>();
employees.add(new Employee(1, "John", "IT", 50000));
```

**Python**
```python
from typing import Generic, TypeVar

T = TypeVar("T")

class Repository(Generic[T]):
    def __init__(self):
        self.items: list[T] = []

    def add(self, item: T) -> None:
        self.items.append(item)

    def get(self, index: int) -> T:
        return self.items[index]

employees = Repository[Employee]()
employees.add(Employee(1, "John", "IT", 50000))
```

**JavaScript**
```javascript
class Repository {
    constructor() {
        this.items = [];
    }

    add(item) {
        this.items.push(item);
    }

    get(index) {
        return this.items[index];
    }
}

const employees = new Repository();
employees.add(new Employee(1, "John", "IT", 50000));
```

**TypeScript**
```typescript
class Repository<T> {
    private items: T[] = [];

    add(item: T): void {
        this.items.push(item);
    }

    get(index: number): T {
        return this.items[index];
    }

    getAll(): T[] {
        return this.items;
    }
}

const employees = new Repository<Employee>();
employees.add(new Employee(1, "John", "IT", 50000));
```

**PowerShell**
```powershell
$employees = [System.Collections.Generic.List[Employee]]::new()
$employees.Add([Employee]::new(1, "John", "IT", 50000))
$firstEmployee = $employees[0]
```

**Bash**
```bash
# Bash arrays hold strings; they do not enforce a generic element type.
employees=("John:IT:50000")
printf '%s\n' "${employees[0]}"
```

# 10. Collections and Data Structures

Collections store and organize groups of objects.

| Collection | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Array | `int[] arr` | `int[] arr` | `list[int]` | `Array` | `number[]` | `[int[]]$arr` | `arr=(...)` |
| List | `List<int>` | `ArrayList<Integer>` | `list` | `Array` | `Array<number>` | `List[int]` | Indexed array |
| Set | `HashSet<int>` | `HashSet<Integer>` | `set` | `Set` | `Set<number>` | `HashSet[int]` | No native set; use associative array keys |
| Dictionary / Map | `Dictionary<int,string>` | `HashMap<Integer,String>` | `dict` | `Map` | `Map<number,string>` | `@{}` (hashtable) | `declare -A map` |
| Queue | `Queue<int>` | `Queue<Integer>` | `collections.deque` | Array / custom queue | Array / custom queue | `Queue[int]` | Array / command-based |
| Stack | `Stack<int>` | `Stack<Integer>` | `list` | Array | Array | `Stack[int]` | Indexed array |
| Linked List | `LinkedList<int>` | `LinkedList<Integer>` | Custom / `collections` | Custom | Custom | `LinkedList[int]` | No native linked list |
| Immutable List | `ImmutableList<T>` | `List.of()` | `tuple` | `Object.freeze()` | `readonly T[]` | No built-in immutable list | No built-in immutable array |

### List Example

**C#**
```csharp
List<string> names = new() { "John", "Mary", "David" };
names.Add("Peter");

foreach (var name in names)
    Console.WriteLine(name);
```

**Java**
```java
List<String> names = new ArrayList<>(
    List.of("John", "Mary", "David"));

names.add("Peter");

for (String name : names)
    System.out.println(name);
```

**Python**
```python
names = ["John", "Mary", "David"]
names.append("Peter")

for name in names:
    print(name)
```

**JavaScript**
```javascript
const names = ["John", "Mary", "David"];
names.push("Peter");

for (const name of names)
    console.log(name);
```

**TypeScript**
```typescript
const names: string[] = ["John", "Mary", "David"];
names.push("Peter");

for (const name of names)
    console.log(name);
```

**PowerShell**
```powershell
$names = [System.Collections.Generic.List[string]]::new()
$names.AddRange([string[]]@("John", "Mary", "David"))
$names.Add("Peter")

foreach ($name in $names) {
    Write-Output $name
}
```

**Bash**
```bash
names=("John" "Mary" "David")
names+=("Peter")

for name in "${names[@]}"; do
    printf '%s\n' "$name"
done
```

# 11. Collection Operations – Filtering, Mapping and Sorting

These operations are common in enterprise development, data processing and API implementations.

| Operation | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Filter | `Where()` | `filter()` | `filter()` | `filter()` | `filter()` | `Where-Object` | `grep` / loop condition |
| Map / Transform | `Select()` | `map()` | `map()` | `map()` | `map()` | `ForEach-Object` | `awk` / loop |
| Find First | `FirstOrDefault()` | `findFirst()` | `next(filter(...))` | `find()` | `find()` | `Where-Object ... \| Select-Object -First 1` | loop / `grep -m 1` |
| Any | `Any()` | `anyMatch()` | `any()` | `some()` | `some()` | `Where-Object ... \| Select-Object -First 1` | conditional loop |
| All | `All()` | `allMatch()` | `all()` | `every()` | `every()` | `Where-Object` for exceptions + count | conditional loop |
| Sort | `OrderBy()` | `sorted()` | `sorted()` | `sort()` | `sort()` | `Sort-Object` | `sort` |
| Reduce | `Aggregate()` | `reduce()` | `reduce()` | `reduce()` | `reduce()` | `Measure-Object` / `ForEach-Object` | `awk` / loop |
| Count | `Count()` | `count()` | `len()` | `length` | `length` | `.Count` / `Measure-Object` | `${#array[@]}` |

### Example – Filter Employees with Salary Greater Than 50,000

**C# – LINQ**
```csharp
var result = employees
    .Where(e => e.Salary > 50000)
    .OrderBy(e => e.Name)
    .Select(e => e.Name)
    .ToList();
```

**Java – Streams**
```java
List<String> result = employees.stream()
    .filter(e -> e.getSalary() > 50000)
    .sorted(Comparator.comparing(Employee::getName))
    .map(Employee::getName)
    .toList();
```

**Python**
```python
result = sorted(
    [e.name for e in employees if e.salary > 50000]
)
```

**JavaScript**
```javascript
const result = employees
    .filter(e => e.salary > 50000)
    .sort((a, b) => a.name.localeCompare(b.name))
    .map(e => e.name);
```

**TypeScript**
```typescript
const result: string[] = employees
    .filter(e => e.salary > 50000)
    .sort((a, b) => a.name.localeCompare(b.name))
    .map(e => e.name);
```

**PowerShell**
```powershell
$result = $employees |
    Where-Object { $_.Salary -gt 50000 } |
    Sort-Object Name |
    Select-Object -ExpandProperty Name
```

**Bash**
```bash
# Example input format: "Name:Salary"; filter and sort the names.
result=$(
    printf '%s\n' "${employees[@]}" |
        awk -F: '$2 > 50000 { print $1 }' |
        sort
)
```

# 12. Exception Handling

Exception handling manages errors without unexpectedly terminating the application.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Try | `try { }` | `try { }` | `try:` | `try { }` | `try { }` | `try { }` | No native try block |
| Catch | `catch (Exception ex)` | `catch (Exception ex)` | `except Exception as ex:` | `catch (ex)` | `catch (ex)` | `catch { }` | Check command exit status / `trap` |
| Finally | `finally { }` | `finally { }` | `finally:` | `finally { }` | `finally { }` | `finally { }` | `trap` cleanup handler |
| Throw | `throw new Exception()` | `throw new Exception()` | `raise Exception()` | `throw new Error()` | `throw new Error()` | `throw "message"` | `return 1` / `exit 1` |
| Custom Exception | Extend `Exception` | Extend `Exception` | Extend `Exception` | Extend `Error` | Extend `Error` | Throw an error record / .NET exception | Exit code and error message |
| Multiple Catch | Multiple catch blocks | Multiple catch blocks | Multiple except blocks | Multiple catch logic | Multiple catch logic | Typed `catch` blocks | Branch on exit status |

### Example

**C#**
```csharp
try
{
    int result = 10 / 0;
}
catch (DivideByZeroException ex)
{
    Console.WriteLine(ex.Message);
}
finally
{
    Console.WriteLine("Completed");
}
```

**Java**
```java
try {
    int result = 10 / 0;
}
catch (ArithmeticException ex) {
    System.out.println(ex.getMessage());
}
finally {
    System.out.println("Completed");
}
```

**Python**
```python
try:
    result = 10 / 0
except ZeroDivisionError as ex:
    print(ex)
finally:
    print("Completed")
```

**JavaScript**
```javascript
try {
    const result = 10 / 0;
    throw new Error("Invalid calculation");
}
catch (ex) {
    console.log(ex.message);
}
finally {
    console.log("Completed");
}
```

**TypeScript**
```typescript
try {
    const result = 10 / 0;
    throw new Error("Invalid calculation");
}
catch (ex: unknown) {
    if (ex instanceof Error)
        console.log(ex.message);
}
finally {
    console.log("Completed");
}
```

**PowerShell**
```powershell
try {
    throw "Invalid calculation"
} catch {
    Write-Output $_.Exception.Message
} finally {
    Write-Output "Completed"
}
```

**Bash**
```bash
set -Ee
trap 'status=$?; printf "Command failed (exit %s)\n" "$status" >&2' ERR
trap 'printf "%s\n" "Completed"' EXIT

result=$((10 / 0))
```

# 13. File Handling

File handling allows applications to read, write, append and manage files.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Read File | `File.ReadAllText()` | `Files.readString()` | `open().read()` | `fs.readFile()` | `fs.readFile()` | `Get-Content -Raw` | `cat` |
| Write File | `File.WriteAllText()` | `Files.writeString()` | `open().write()` | `fs.writeFile()` | `fs.writeFile()` | `Set-Content` | `printf ... > file` |
| Append File | `File.AppendAllText()` | `Files.writeString()` with APPEND | `open(..., "a")` | `fs.appendFile()` | `fs.appendFile()` | `Add-Content` | `printf ... >> file` |
| Delete File | `File.Delete()` | `Files.delete()` | `os.remove()` | `fs.unlink()` | `fs.unlink()` | `Remove-Item` | `rm` |
| File Exists | `File.Exists()` | `Files.exists()` | `os.path.exists()` | `fs.existsSync()` | `fs.existsSync()` | `Test-Path -PathType Leaf` | `[[ -f file ]]` |

### Example – Write and Read a File

**C#**
```csharp
File.WriteAllText("employee.txt", "John");
string content = File.ReadAllText("employee.txt");
Console.WriteLine(content);
```

**Java**
```java
Path path = Path.of("employee.txt");

Files.writeString(path, "John");
String content = Files.readString(path);

System.out.println(content);
```

**Python**
```python
with open("employee.txt", "w") as file:
    file.write("John")

with open("employee.txt", "r") as file:
    content = file.read()

print(content)
```

**JavaScript – Node.js**
```javascript
const fs = require("fs");

fs.writeFileSync("employee.txt", "John");

const content = fs.readFileSync(
    "employee.txt", "utf8");

console.log(content);
```

**TypeScript – Node.js**
```typescript
import * as fs from "node:fs";

fs.writeFileSync("employee.txt", "John");

const content: string = fs.readFileSync(
    "employee.txt", "utf8");

console.log(content);
```

**PowerShell**
```powershell
Set-Content -Path "employee.txt" -Value "John"
$content = Get-Content -Path "employee.txt" -Raw
Write-Output $content
```

**Bash**
```bash
printf '%s' "John" > employee.txt
content=$(<employee.txt)
printf '%s\n' "$content"
```

# 14. Asynchronous Programming

Asynchronous programming allows applications to perform operations without blocking the calling thread or event loop while waiting for I/O.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Async Function | `async Task` | `CompletableFuture` / async libraries | `async def` | `async function` | `async function` | `Start-Job` / async .NET APIs | Background jobs with `&` |
| Await | `await` | `get()` / framework-specific await | `await` | `await` | `await` | `Wait-Job` / `Receive-Job` | `wait` |
| Async Return | `Task<T>` | `CompletableFuture<T>` | Coroutine | `Promise<T>` | `Promise<T>` | Job / `Task<T>` | Process exit status / output |
| Parallel Tasks | `Task.WhenAll()` | `CompletableFuture.allOf()` | `asyncio.gather()` | `Promise.all()` | `Promise.all()` | `ForEach-Object -Parallel` / jobs | Background jobs + `wait` |
| Delay | `Task.Delay()` | `Thread.sleep()` / scheduled executor | `asyncio.sleep()` | `setTimeout()` / Promise | `setTimeout()` / Promise | `Start-Sleep` | `sleep` |

### Example – Fetch Employee Data

**C#**
```csharp
public async Task<string> GetEmployeeAsync()
{
    using var client = new HttpClient();

    return await client.GetStringAsync(
        "https://api.example.com/employees");
}
```

**Java**
```java
public CompletableFuture<String> getEmployeeAsync() {
    HttpClient client = HttpClient.newHttpClient();

    HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("https://api.example.com/employees"))
        .build();

    return client.sendAsync(
        request, HttpResponse.BodyHandlers.ofString())
        .thenApply(HttpResponse::body);
}
```

**Python**
```python
import asyncio
import aiohttp

async def get_employee():
    async with aiohttp.ClientSession() as session:
        async with session.get(
            "https://api.example.com/employees"
        ) as response:
            return await response.text()

result = asyncio.run(get_employee())
```

**JavaScript**
```javascript
async function getEmployee() {
    const response = await fetch(
        "https://api.example.com/employees"
    );

    return await response.text();
}
```

**TypeScript**
```typescript
async function getEmployee(): Promise<string> {
    const response = await fetch(
        "https://api.example.com/employees"
    );

    return await response.text();
}
```

**PowerShell**
```powershell
$job = Start-Job -ScriptBlock {
    Invoke-RestMethod -Uri "https://api.example.com/employees" -Method Get
}

Wait-Job $job
$response = Receive-Job $job
Remove-Job $job
```

**Bash**
```bash
curl --fail --silent --show-error \
    "https://api.example.com/employees" > employee-response.json &
request_pid=$!
wait "$request_pid"
```

# 15. Multithreading and Concurrency

Concurrency enables multiple operations to make progress during overlapping periods. Multithreading uses multiple threads to execute work.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Create Thread | `new Thread()` | `new Thread()` | `threading.Thread()` | Web Worker / Worker Threads | Web Worker / Worker Threads | `Start-ThreadJob` / .NET threads | Background process with `&` |
| Start Thread | `Start()` | `start()` | `start()` | `postMessage()` | `postMessage()` | `Start-Job` / `Start-ThreadJob` | Append `&` |
| Wait / Join | `Join()` | `join()` | `join()` | Message protocol / Promise | Message protocol / Promise | `Wait-Job` | `wait` |
| Lock | `lock` | `synchronized` | `threading.Lock()` | Shared memory synchronization | Shared memory synchronization | .NET synchronization primitives | `flock` (external utility) |
| Thread Pool | `ThreadPool` / Task Scheduler | `ExecutorService` | `ThreadPoolExecutor` | Worker Thread Pool | Worker Thread Pool | `ForEach-Object -Parallel` runspace pool | No native thread pool |
| Parallel Execution | `Parallel.For()` | Parallel Streams | ProcessPoolExecutor | Worker Threads | Worker Threads | `ForEach-Object -Parallel` | Background processes |
| Async I/O | `async/await` | CompletableFuture | asyncio | Promise / async-await | Promise / async-await | Async .NET APIs / jobs | External commands / background jobs |

### Example – Create a Thread

**C#**
```csharp
Thread thread = new Thread(() =>
{
    Console.WriteLine("Executing in thread");
});

thread.Start();
thread.Join();
```

**Java**
```java
Thread thread = new Thread(() -> {
    System.out.println("Executing in thread");
});

thread.start();
thread.join();
```

**Python**
```python
import threading

def worker():
    print("Executing in thread")

thread = threading.Thread(target=worker)

thread.start()
thread.join()
```

**JavaScript – Node.js**
```javascript
const { Worker } = require("node:worker_threads");

const worker = new Worker("./worker.js");

worker.on("message", message => {
    console.log(message);
});
```

**TypeScript – Node.js**
```typescript
import { Worker } from "node:worker_threads";

const worker = new Worker("./worker.js");

worker.on("message", (message: string) => {
    console.log(message);
});
```

**PowerShell**
```powershell
$job = Start-ThreadJob -ScriptBlock {
    "Executing in a background thread"
}

Wait-Job $job
Receive-Job $job
Remove-Job $job
```

**Bash**
```bash
worker() {
    printf '%s\n' "Executing in a background process"
}

worker &
worker_pid=$!
wait "$worker_pid"
```

**Important concurrency differences:**

- C# supports multithreading, thread pools, parallel programming and asynchronous I/O.
- Java provides threads, executors, virtual threads and CompletableFuture.
- Python's standard CPython implementation has a GIL that limits simultaneous execution of Python bytecode across threads; multiprocessing is useful for CPU-bound work.
- JavaScript normally executes application code on a single event-loop thread, but supports Web Workers and Node.js Worker Threads.
- TypeScript compiles to JavaScript and uses the same concurrency model as the target JavaScript runtime.

# 16. Delegates, Events and Callbacks

These mechanisms allow one component to invoke functionality provided by another component.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Function Reference | Delegate | Functional Interface | Function object | Function reference | Function type | Script block / command name | Function name |
| Callback | `Action<T>` | `Consumer<T>` | Function argument | Callback function | Function type | Script block parameter | Function name argument |
| Event | `event EventHandler` | Listener / Observer | Custom callbacks | EventEmitter / DOM events | EventEmitter / DOM events | .NET events / event handlers | Signals / traps |
| Lambda | `x => x * 2` | `x -> x * 2` | `lambda x: x * 2` | `x => x * 2` | `x => x * 2` | `{ param($x) $x * 2 }` | No native lambda syntax |
| Predicate | `Predicate<T>` | `Predicate<T>` | Callable / function | Callback | `(x: T) => boolean` | Script block returning Boolean | Test expression / function status |

### Example – Callback

**C#**
```csharp
Action<string> callback = message =>
    Console.WriteLine(message);

callback("Employee Created");
```

**Java**
```java
Consumer<String> callback =
    message -> System.out.println(message);

callback.accept("Employee Created");
```

**Python**
```python
def callback(message):
    print(message)

callback("Employee Created")
```

**JavaScript**
```javascript
const callback = message => console.log(message);

callback("Employee Created");
```

**TypeScript**
```typescript
type Callback = (message: string) => void;

const callback: Callback = message =>
    console.log(message);

callback("Employee Created");
```

**PowerShell**
```powershell
$callback = { param($message) Write-Output $message }
& $callback "Employee Created"
```

**Bash**
```bash
callback() {
    printf '%s\n' "$1"
}

callback "Employee Created"
```

# 17. Enumerations

Enums define a fixed set of named constants.

| Language | Example |
|---|---|
| C# | `enum Status { Active, Inactive }` |
| Java | `enum Status { ACTIVE, INACTIVE }` |
| Python | `class Status(Enum): ACTIVE = 1` |
| JavaScript | `const Status = Object.freeze({...})` |
| TypeScript | `enum Status { Active, Inactive }` |
| PowerShell | `enum Status { Active; Inactive }` |
| Bash | No native enum; use constants or `case` |

### Example

**C#**
```csharp
public enum EmployeeStatus
{
    Active,
    Inactive,
    OnLeave
}

EmployeeStatus status = EmployeeStatus.Active;
```

**Java**
```java
enum EmployeeStatus {
    ACTIVE,
    INACTIVE,
    ON_LEAVE
}

EmployeeStatus status = EmployeeStatus.ACTIVE;
```

**Python**
```python
from enum import Enum

class EmployeeStatus(Enum):
    ACTIVE = 1
    INACTIVE = 2
    ON_LEAVE = 3

status = EmployeeStatus.ACTIVE
```

**JavaScript**
```javascript
const EmployeeStatus = Object.freeze({
    ACTIVE: "ACTIVE",
    INACTIVE: "INACTIVE",
    ON_LEAVE: "ON_LEAVE"
});

const status = EmployeeStatus.ACTIVE;
```

**TypeScript**
```typescript
enum EmployeeStatus {
    Active,
    Inactive,
    OnLeave
}

const status: EmployeeStatus = EmployeeStatus.Active;
```

**PowerShell**
```powershell
enum EmployeeStatus {
    Active
    Inactive
    OnLeave
}

$status = [EmployeeStatus]::Active
```

**Bash**
```bash
EMPLOYEE_STATUS_ACTIVE="active"
EMPLOYEE_STATUS_INACTIVE="inactive"
EMPLOYEE_STATUS_ON_LEAVE="on-leave"

status=$EMPLOYEE_STATUS_ACTIVE
```

# 18. Records, Structs and Data Classes

These constructs are useful for representing data-oriented objects.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Record | `record Employee(...)` | `record Employee(...)` (16+) | `@dataclass` | No native record class | Interface / type | `class Employee { }` / `PSCustomObject` | Associative array |
| Struct | `struct Employee` | No user-defined struct | No native struct | No native struct | No native struct | .NET structs can be used | No native struct |
| Data Class | `record` / class | `record` | `@dataclass` | Object / class | Class / interface | `class` / `PSCustomObject` | Associative array |
| Value Equality | Records | Records | Dataclass with `eq=True` | Usually reference equality | Usually reference equality | No automatic value equality | Compare fields explicitly |
| Immutable Data | `readonly record struct` / immutable record | Record with final fields | `frozen=True` | `Object.freeze()` | `readonly` | No built-in immutable class | `readonly` variables; no immutable arrays |

### Example

**C#**
```csharp
public record Employee(
    int Id,
    string Name,
    string Department
);

var emp = new Employee(1, "John", "IT");
```

**Java**
```java
public record Employee(
    int id,
    String name,
    String department
) {}

Employee emp = new Employee(1, "John", "IT");
```

**Python**
```python
from dataclasses import dataclass

@dataclass
class Employee:
    id: int
    name: str
    department: str

emp = Employee(1, "John", "IT")
```

**JavaScript**
```javascript
const employee = Object.freeze({
    id: 1,
    name: "John",
    department: "IT"
});
```

**TypeScript**
```typescript
interface Employee {
    readonly id: number;
    readonly name: string;
    readonly department: string;
}

const employee: Employee = {
    id: 1,
    name: "John",
    department: "IT"
};
```

**PowerShell**
```powershell
$employee = [pscustomobject]@{
    Id = 1
    Name = "John"
    Department = "IT"
}
```

**Bash**
```bash
declare -A employee=(
    [id]=1
    [name]="John"
    [department]="IT"
)
printf '%s (%s)\n' "${employee[name]}" "${employee[department]}"
```

# 19. Serialization and JSON

Serialization converts objects into a format suitable for storage or communication. JSON is widely used for REST APIs and distributed systems.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Object to JSON | `JsonSerializer.Serialize()` | Jackson / Gson | `json.dumps()` | `JSON.stringify()` | `JSON.stringify()` | `ConvertTo-Json` | `jq -n` / manual escaping |
| JSON to Object | `JsonSerializer.Deserialize<T>()` | Jackson / Gson | `json.loads()` | `JSON.parse()` | `JSON.parse()` | `ConvertFrom-Json` | `jq` |
| JSON Library | System.Text.Json | Jackson / Gson | json | Built-in JSON | Built-in JSON | Built-in JSON cmdlets | External `jq` commonly used |
| Custom Mapping | Attributes | Annotations | Custom encoder / dataclass | Custom mapping | Interfaces / mapping | `Select-Object` / hashtable | `jq` filters |

### Example

**C#**
```csharp
using System.Text.Json;

string json = JsonSerializer.Serialize(employee);

Employee? emp = JsonSerializer.Deserialize<Employee>(json);
```

**Java**
```java
ObjectMapper mapper = new ObjectMapper();

String json = mapper.writeValueAsString(employee);

Employee emp = mapper.readValue(json, Employee.class);
```

**Python**
```python
import json

employee_data = {
    "id": 1,
    "name": "John",
    "department": "IT"
}

json_data = json.dumps(employee_data)

employee = json.loads(json_data)
```

**JavaScript**
```javascript
const json = JSON.stringify(employee);

const emp = JSON.parse(json);
```

**TypeScript**
```typescript
const json: string = JSON.stringify(employee);

const emp: Employee = JSON.parse(json) as Employee;
```

**PowerShell**
```powershell
$employee = [pscustomobject]@{
    id = 1
    name = "John"
    department = "IT"
}

$json = $employee | ConvertTo-Json
$employeeFromJson = $json | ConvertFrom-Json
```

**Bash**
```bash
json=$(jq -n \
    --arg name "John" \
    --arg department "IT" \
    '{id: 1, name: $name, department: $department}')

employee_name=$(jq -r '.name' <<< "$json")
```

Note: A TypeScript type assertion does not validate the JSON at runtime. Validate external data before trusting it.

# 20. Unit Testing

Unit testing verifies individual methods and components independently.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Common Framework | xUnit / NUnit / MSTest | JUnit | pytest / unittest | Jest / Vitest | Jest / Vitest | Pester | Bats-core |
| Test Annotation | `[Fact]` / `[Test]` | `@Test` | `def test_...()` | `test()` / `it()` | `test()` / `it()` | `Describe` / `It` blocks | `@test` |
| Assertion | `Assert.Equal()` | `assertEquals()` | `assert` / `assertEqual()` | `expect().toBe()` | `expect().toBe()` | `Should -Be` | `[[ ... ]]` / `run` |
| Setup | `[SetUp]` / Constructor | `@BeforeEach` | Fixture | `beforeEach()` | `beforeEach()` | `BeforeAll` / `BeforeEach` | `setup()` |
| Teardown | `[TearDown]` | `@AfterEach` | Fixture teardown | `afterEach()` | `afterEach()` | `AfterAll` / `AfterEach` | `teardown()` |
| Mocking | Moq / NSubstitute | Mockito | unittest.mock | Jest mocks / Vitest | Jest mocks / Vitest | Pester mocks | Stub functions / commands |

### Example – Test Addition

**C# – xUnit**
```csharp
public class Calculator
{
    public int Add(int a, int b) => a + b;
}

public class CalculatorTests
{
    [Fact]
    public void Add_ShouldReturnSum()
    {
        var calculator = new Calculator();

        int result = calculator.Add(10, 20);

        Assert.Equal(30, result);
    }
}
```

**Java – JUnit 5**
```java
class Calculator {
    public int add(int a, int b) {
        return a + b;
    }
}

class CalculatorTest {
    @Test
    void addShouldReturnSum() {
        Calculator calculator = new Calculator();

        int result = calculator.add(10, 20);

        assertEquals(30, result);
    }
}
```

**Python – pytest**
```python
class Calculator:
    def add(self, a, b):
        return a + b

def test_add_should_return_sum():
    calculator = Calculator()

    result = calculator.add(10, 20)

    assert result == 30
```

**JavaScript – Jest**
```javascript
class Calculator {
    add(a, b) {
        return a + b;
    }
}

test("add should return sum", () => {
    const calculator = new Calculator();

    expect(calculator.add(10, 20)).toBe(30);
});
```

**PowerShell – Pester**
```powershell
Describe "Calculator" {
    It "adds two numbers" {
        function Add-Numbers([int]$a, [int]$b) { $a + $b }

        Add-Numbers 10 20 | Should -Be 30
    }
}
```

**Bash – Bats**
```bash
#!/usr/bin/env bats

add() {
    printf '%s\n' "$(( $1 + $2 ))"
}

@test "adds two numbers" {
    [ "$(add 10 20)" -eq 30 ]
}
```

**TypeScript – Jest**
```typescript
class Calculator {
    add(a: number, b: number): number {
        return a + b;
    }
}

test("add should return sum", () => {
    const calculator = new Calculator();

    expect(calculator.add(10, 20)).toBe(30);
});
```

# 21. Reflection and Metadata

Reflection allows applications to inspect types, classes, methods and properties at runtime.

| Language Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Get Class Type | `typeof(Employee)` | `Employee.class` | `type(employee)` | `employee.constructor` | Runtime JavaScript reflection | `$employee.GetType()` | No native type reflection |
| Get Properties | `GetProperties()` | `getDeclaredFields()` | `vars()` / `dir()` | `Object.keys()` | `Object.keys()` | `$employee \| Get-Member -MemberType Properties` | No native object properties |
| Get Methods | `GetMethods()` | `getDeclaredMethods()` | `dir()` / `inspect` | `Object.getOwnPropertyNames()` | Runtime JavaScript reflection | `$employee \| Get-Member -MemberType Methods` | Functions can be listed with `declare -F` |
| Attributes / Annotations | Attributes | Annotations | Decorators | Decorators | Decorators | Attributes / .NET reflection | No native equivalent |
| Dynamic Invocation | `MethodInfo.Invoke()` | `Method.invoke()` | `getattr()` | `Reflect.apply()` | `Reflect.apply()` | `& $commandName` / reflection | `"$function_name" args` |

### Example

**C#**
```csharp
Type type = typeof(Employee);

foreach (var property in type.GetProperties())
{
    Console.WriteLine(property.Name);
}
```

**Java**
```java
Class<?> type = Employee.class;

for (var field : type.getDeclaredFields()) {
    System.out.println(field.getName());
}
```

**Python**
```python
import inspect

for name, value in inspect.getmembers(employee):
    if not name.startswith("_"):
        print(name)
```

**JavaScript**
```javascript
console.log(Object.keys(employee));

console.log(
    Object.getOwnPropertyNames(
        Object.getPrototypeOf(employee)
    )
);
```

**TypeScript**
```typescript
console.log(Object.keys(employee));

console.log(
    Object.getOwnPropertyNames(
        Object.getPrototypeOf(employee)
    )
);
```

Note: TypeScript interfaces, type aliases and generic parameters are erased during compilation. They cannot be inspected directly at runtime.

**PowerShell**
```powershell
$employee | Get-Member -MemberType Properties
$employee.GetType().FullName
```

**Bash**
```bash
# Bash can list declared functions, but has no object/type reflection.
declare -F
```

# 22. Dependency Injection

Dependency Injection (DI) provides required dependencies to a class instead of having the class create those dependencies itself.

| Language | Common DI Approach |
|---|---|
| C# | Microsoft.Extensions.DependencyInjection |
| Java | Spring Framework / Jakarta CDI |
| Python | Constructor injection / dependency-injector |
| JavaScript | Constructor injection / DI libraries |
| TypeScript | Constructor injection / Angular / NestJS |
| PowerShell | Constructor injection / .NET DI containers |
| Bash | Pass values or command names as function arguments |

### Example – Constructor Injection

**C#**
```csharp
public interface ILogger
{
    void Log(string message);
}

public class EmployeeService
{
    private readonly ILogger logger;

    public EmployeeService(ILogger logger)
    {
        this.logger = logger;
    }

    public void CreateEmployee()
    {
        logger.Log("Employee Created");
    }
}
```

**Java**
```java
interface Logger {
    void log(String message);
}

class EmployeeService {
    private final Logger logger;

    public EmployeeService(Logger logger) {
        this.logger = logger;
    }

    public void createEmployee() {
        logger.log("Employee Created");
    }
}
```

**Python**
```python
class EmployeeService:
    def __init__(self, logger):
        self.logger = logger

    def create_employee(self):
        self.logger.log("Employee Created")
```

**JavaScript**
```javascript
class EmployeeService {
    constructor(logger) {
        this.logger = logger;
    }

    createEmployee() {
        this.logger.log("Employee Created");
    }
}
```

**TypeScript**
```typescript
interface Logger {
    log(message: string): void;
}

class EmployeeService {
    constructor(private logger: Logger) {}

    createEmployee(): void {
        this.logger.log("Employee Created");
    }
}
```

**PowerShell**
```powershell
class EmployeeService {
    [object]$Logger

    EmployeeService([object]$logger) {
        $this.Logger = $logger
    }

    [void] CreateEmployee() {
        $this.Logger.Log("Employee Created")
    }
}
```

**Bash**
```bash
create_employee() {
    local logger_command=$1
    "$logger_command" "Employee Created"
}

log_message() { printf '%s\n' "$1"; }
create_employee log_message
```

# 23. Database Access

Database access is a fundamental requirement for enterprise applications.

| Language | Common Technology | Example |
|---|---|---|
| C# | Entity Framework Core / ADO.NET | `DbContext`, `DbSet<T>` |
| Java | JDBC / JPA / Hibernate | `EntityManager`, `Repository` |
| Python | SQLAlchemy / Django ORM | `Session`, `Model` |
| JavaScript | Prisma / Sequelize / Knex | `PrismaClient` |
| TypeScript | Prisma / TypeORM / Sequelize | `PrismaClient` |
| PowerShell | ADO.NET / `Invoke-Sqlcmd` (SqlServer module) | `SqlConnection`, `Invoke-Sqlcmd` |
| Bash | Database CLI clients (for example `psql`) | `psql`, `sqlite3` |

### Example – SQL Query

The following SQL is language-independent:

```sql
SELECT Id, Name, Department, Salary
FROM Employees
WHERE Salary > 50000
ORDER BY Name;
```

### Example – C# Entity Framework Core

```csharp
var employees = await dbContext.Employees
    .Where(e => e.Salary > 50000)
    .OrderBy(e => e.Name)
    .ToListAsync();
```

### Example – Java JDBC

```java
String sql = """
    SELECT Id, Name, Department, Salary
    FROM Employees
    WHERE Salary > ?
    ORDER BY Name
    """;

try (PreparedStatement statement =
         connection.prepareStatement(sql)) {

    statement.setDouble(1, 50000);

    try (ResultSet result = statement.executeQuery()) {
        while (result.next()) {
            System.out.println(result.getString("Name"));
        }
    }
}
```

### Example – Python SQLAlchemy

```python
employees = (
    session.query(Employee)
    .filter(Employee.salary > 50000)
    .order_by(Employee.name)
    .all()
)
```

### Example – JavaScript with Prisma

```javascript
const employees = await prisma.employee.findMany({
    where: {
        salary: {
            gt: 50000
        }
    },
    orderBy: {
        name: "asc"
    }
});
```

### Example – TypeScript with Prisma

```typescript
const employees = await prisma.employee.findMany({
    where: {
        salary: {
            gt: 50000
        }
    },
    orderBy: {
        name: "asc"
    }
});
```

### Example – PowerShell with a database command

```powershell
Invoke-Sqlcmd `
    -ServerInstance "localhost" `
    -Database "Company" `
    -Query "SELECT Id, Name FROM Employees WHERE Salary > 50000 ORDER BY Name;"
```

### Example – Bash with PostgreSQL

```bash
psql "$DATABASE_URL" \
    --no-psqlrc \
    --command 'SELECT id, name FROM employees WHERE salary > 50000 ORDER BY name;'
```

# 24. REST API and HTTP Client

REST APIs enable communication between distributed applications over HTTP.

| Language | Common HTTP Client |
|---|---|
| C# | `HttpClient` |
| Java | `HttpClient`, Spring WebClient |
| Python | `requests`, `httpx` |
| JavaScript | `fetch`, Axios |
| TypeScript | `fetch`, Axios |
| PowerShell | `Invoke-RestMethod`, `Invoke-WebRequest` |
| Bash | `curl`, `wget` |

### Example – GET Employee API

**C#**
```csharp
using var client = new HttpClient();

var response = await client.GetAsync(
    "https://api.example.com/employees");

response.EnsureSuccessStatusCode();

string result = await response.Content.ReadAsStringAsync();
```

**Java**
```java
HttpClient client = HttpClient.newHttpClient();

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/employees"))
    .GET()
    .build();

HttpResponse<String> response = client.send(
    request, HttpResponse.BodyHandlers.ofString());

System.out.println(response.body());
```

**Python**
```python
import requests

response = requests.get(
    "https://api.example.com/employees",
    timeout=10
)

response.raise_for_status()

print(response.json())
```

**JavaScript**
```javascript
const response = await fetch(
    "https://api.example.com/employees"
);

if (!response.ok) {
    throw new Error("API request failed");
}

const employees = await response.json();
```

**TypeScript**
```typescript
const response = await fetch(
    "https://api.example.com/employees"
);

if (!response.ok) {
    throw new Error("API request failed");
}

const employees: Employee[] = await response.json();
```

Note: The TypeScript example assumes the API response matches the Employee shape. Runtime validation is recommended for external API responses.

**PowerShell**
```powershell
$employees = Invoke-RestMethod `
    -Uri "https://api.example.com/employees" `
    -Method Get

$employees
```

**Bash**
```bash
curl --fail --silent --show-error \
    "https://api.example.com/employees"
```

# 25. Functional Programming Concepts

Functional programming emphasizes functions, immutable data and transformations.

| Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Lambda | `x => x * 2` | `x -> x * 2` | `lambda x: x * 2` | `x => x * 2` | `x => x * 2` | `{ param($x) $x * 2 }` | No native lambda syntax |
| Map | `Select()` | `map()` | `map()` | `map()` | `map()` | `ForEach-Object` | `awk` / loop |
| Filter | `Where()` | `filter()` | `filter()` | `filter()` | `filter()` | `Where-Object` | `grep` / loop |
| Reduce | `Aggregate()` | `reduce()` | `reduce()` | `reduce()` | `reduce()` | `Measure-Object` / `ForEach-Object` | `awk` / loop |
| Immutable Data | Records | Records / final | Tuple / frozen dataclass | `Object.freeze()` | `readonly` | No built-in immutable records | `readonly` variables; no immutable arrays |
| Higher-Order Function | `Func<T,R>` | Functional interfaces | Functions as objects | Functions as values | Function types | Script blocks / delegates | Function names passed to functions |

### Example – Calculate Total Salary

**C#**
```csharp
double total = employees.Sum(e => e.Salary);
```

**Java**
```java
double total = employees.stream()
    .mapToDouble(Employee::getSalary)
    .sum();
```

**Python**
```python
total = sum(e.salary for e in employees)
```

**JavaScript**
```javascript
const total = employees.reduce(
    (sum, e) => sum + e.salary, 0
);
```

**TypeScript**
```typescript
const total: number = employees.reduce(
    (sum, e) => sum + e.salary, 0
);
```

**PowerShell**
```powershell
$total = ($employees | Measure-Object -Property Salary -Sum).Sum
```

**Bash**
```bash
# Example input format: "Name:Salary".
total=$(printf '%s\n' "${employees[@]}" |
    awk -F: '{ sum += $2 } END { print sum }')
```

# 26. Language Runtime and Compilation

Understanding execution models helps when designing cross-language applications.

| Concept | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Source Extension | `.cs` | `.java` | `.py` | `.js` | `.ts` | `.ps1` | `.sh` |
| Compilation Output | IL / Assemblies | Bytecode / `.class` | Bytecode / cache (implementation dependent) | Engine-dependent | JavaScript | Usually interpreted; can compile to assemblies | Interpreted by shell |
| Runtime | .NET CLR | JVM | Python Runtime | JavaScript Engine | JavaScript Engine | .NET runtime | Bash process / OS |
| Static Typing | Yes | Yes | No (optional annotations) | No | Yes | Optional type constraints | No |
| Garbage Collection | Yes | Yes | Yes | Yes | Inherited from JS | .NET managed runtime | No language-level GC |
| JIT Compilation | Supported | Supported | Implementation-dependent | Common in modern engines | Inherited from JS | .NET runtime-dependent | No |
| Native Compilation | AOT options | Native Image options | Tools available | Engine-dependent | Via other compilation toolchains | No standard script AOT; can call compiled .NET binaries | No standard compilation |

# 27. Important Language-Specific Features

Some language features do not have direct equivalents in other languages.

| Feature | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| LINQ | Native | Streams | Comprehensions / itertools | Array methods | Array methods | Pipeline cmdlets | Pipes / external text tools |
| Delegates | Native | Functional interfaces | Function objects | Functions | Function types | Script blocks / delegates | Functions |
| Extension Methods | Native | No native equivalent | Functions / monkey patching | Functions / prototypes | Functions / prototypes | No native syntax; .NET extension methods can be called statically | Functions / sourced scripts |
| Properties | Native | Getter / Setter methods | `@property` | Getters / Setters | Getters / Setters | Class properties | No native properties |
| Operator Overloading | Supported | Limited / no general support | Supported | Not supported | Not supported | Not supported | Not supported |
| Structs | Native | No user-defined value structs | No native struct | No native struct | No native struct | .NET structs can be used | No native struct |
| Pattern Matching | Native | Modern Java versions | `match` | `switch` / patterns | `switch` / narrowing | `switch` / `-is` | `case` / `[[ =~ ]]` |
| Async/Await | Native | No native language-level async/await | Native | Native | Native | Async .NET APIs / jobs | Background jobs / `wait` |
| Reflection | Native | Native | Native | Runtime introspection | Runtime JS reflection | .NET reflection / `Get-Member` | No native reflection |
| Attributes / Decorators | Attributes | Annotations | Decorators | Decorators | Decorators | Attributes | No native equivalent |
| Preprocessor | `#if`, `#define` | No general equivalent | No general equivalent | No general equivalent | No general equivalent | No general equivalent | No general equivalent |
| Unsafe Code | `unsafe` | JNI / lower-level APIs | Native extensions | Native APIs | Native APIs | .NET interop / unsafe APIs | External native utilities |

---

# 28. Quick Reference – Equivalent Concepts

| Concept | C# | Java | Python | JavaScript | TypeScript | PowerShell | Bash |
|---|---|---|---|---|---|---|---|
| Print Output | `Console.WriteLine()` | `System.out.println()` | `print()` | `console.log()` | `console.log()` | `Write-Output` | `printf` |
| String Length | `str.Length` | `str.length()` | `len(str)` | `str.length` | `str.length` | `$str.Length` | `${#str}` |
| Array Length | `arr.Length` | `arr.length` | `len(arr)` | `arr.length` | `arr.length` | `$arr.Count` | `${#arr[@]}` |
| String Contains | `str.Contains()` | `str.contains()` | `in` | `str.includes()` | `str.includes()` | `$str.Contains()` | `[[ $str == *"$substring"* ]]` |
| String Replace | `Replace()` | `replace()` | `replace()` | `replace()` | `replace()` | `$str.Replace()` | `${str//old/new}` |
| String Split | `Split()` | `split()` | `split()` | `split()` | `split()` | `$str -split ','` | `IFS=',' read -ra parts <<< "$str"` |
| String Join | `string.Join()` | `String.join()` | `join()` | `join()` | `join()` | `-join` | `IFS=','; joined="${arr[*]}"` |
| Convert to Integer | `int.Parse()` | `Integer.parseInt()` | `int()` | `Number.parseInt()` | `Number.parseInt()` | `[int]$value` | `value=$((value))` |
| Current Date | `DateTime.Now` | `LocalDateTime.now()` | `datetime.now()` | `new Date()` | `new Date()` | `Get-Date` | `date` |
| Generate GUID | `Guid.NewGuid()` | `UUID.randomUUID()` | `uuid.uuid4()` | `crypto.randomUUID()` | `crypto.randomUUID()` | `[guid]::NewGuid()` | `uuidgen` (external utility) |
| Sleep | `Thread.Sleep()` | `Thread.sleep()` | `time.sleep()` | `setTimeout()` | `setTimeout()` | `Start-Sleep` | `sleep` |
| Type Check | `is` | `instanceof` | `isinstance()` | `typeof` / `instanceof` | `typeof` / `instanceof` | `$value -is [string]` | String tests / `[[ ... ]]` |
| Null Check | `x == null` | `x == null` | `x is None` | `x === null` | `x === null` | `$null -eq $x` | `[[ -z ${x:-} ]]` |
| Current Working Directory | `Directory.GetCurrentDirectory()` | `System.getProperty("user.dir")` | `os.getcwd()` | `process.cwd()` | `process.cwd()` | `Get-Location` | `pwd` |
| Environment Variable | `Environment.GetEnvironmentVariable()` | `System.getenv()` | `os.getenv()` | `process.env` | `process.env` | `$env:NAME` | `$NAME` |

---

# 29. Recommended Learning Order

For developers learning multiple languages, follow this sequence:

| Order | Topic | What to Learn |
|---|---|---|
| 1 | Fundamentals | Variables, data types, operators |
| 2 | Control Flow | If, switch, loops |
| 3 | Functions | Methods, parameters, return types, lambdas |
| 4 | OOP | Classes, objects, encapsulation |
| 5 | OOP Advanced | Inheritance, polymorphism, abstraction |
| 6 | Interfaces | Contracts and implementation |
| 7 | Generics | Generic classes, methods and constraints |
| 8 | Collections | Lists, sets, maps, queues, stacks |
| 9 | Functional Programming | Filter, map, reduce, streams, LINQ |
| 10 | Error Handling | Exceptions and custom exceptions |
| 11 | File Handling | Read, write, streams and serialization |
| 12 | Async Programming | Tasks, promises, coroutines and await |
| 13 | Concurrency | Threads, synchronization and parallelism |
| 14 | Testing | Unit tests, mocks and assertions |
| 15 | Enterprise Development | Dependency Injection, REST APIs, databases |
| 16 | Advanced | Reflection, design patterns and performance |

---

# 30. Important Takeaways

1. **C# and Java:** Both are statically typed, object-oriented languages with mature enterprise ecosystems. C# provides LINQ, delegates, properties and language-level async/await. Java provides streams, functional interfaces, records and a mature concurrency ecosystem.

2. **Python:** Focuses on simplicity and productivity. It supports object-oriented and functional programming, dynamic typing, type hints and extensive automation and data-processing libraries.

3. **JavaScript:** The primary language of web browsers and also widely used on servers through Node.js. It uses dynamic typing, promises, an event loop and prototype-based inheritance.

4. **TypeScript:** Adds static type checking, interfaces, generics, access modifiers and other compile-time features to JavaScript. It compiles to JavaScript.

5. **PowerShell:** Combines .NET integration with an object-based pipeline, making it well suited to Windows administration, automation and scripting.

6. **Bash:** A command-oriented shell used to automate processes and compose operating-system utilities. It is not a general-purpose object-oriented language, so several comparisons show scripting idioms rather than direct feature equivalents.

7. **Common concepts:** Most languages support functions, collections, error handling and testing, but their implementation and runtime behaviour differ. Shells often use different patterns instead of class-based features.

8. **Architecture matters more than syntax:** Understanding OOP, SOLID, design patterns, concurrency, APIs, testing and distributed systems makes it easier to switch between languages.

---

## Reference Documentation

- C#: https://learn.microsoft.com/en-us/dotnet/csharp/
- Java: https://docs.oracle.com/en/java/
- Python: https://docs.python.org/3/
- JavaScript: https://developer.mozilla.org/en-US/docs/Web/JavaScript
- TypeScript: https://www.typescriptlang.org/docs/
- PowerShell: https://learn.microsoft.com/en-us/powershell/
- Bash: https://www.gnu.org/software/bash/manual/

**Document scope:** Practical cross-language reference. Examples are illustrative snippets; some require imports, framework dependencies, runtime setup or surrounding class definitions. Version-specific features are marked where relevant.

<!-- CHECKPOINT id="ckpt_mxn19fev_4cb553" time="2026-12-14T08:51:08.743Z" note="auto" fixes=0 questions=0 highlights=0 sections="7.4 Abstraction" -->
