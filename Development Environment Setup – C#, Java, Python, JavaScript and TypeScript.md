# Development Environment Setup – C#, Java, Python, JavaScript and TypeScript

**Purpose:** Step-by-step guide to installing development tools, creating projects, managing dependencies, compiling, running applications and executing unit tests.

**Operating System:** Windows 10 / Windows 11

**IDE:** Visual Studio / Eclipse / Visual Studio Code

---

# 1. C# Development Environment

## 1.1 Required Software

| Software | Purpose | Download |
|---|---|---|
| .NET SDK | Compiler, runtime, CLI and development tools | https://dotnet.microsoft.com/download |
| Visual Studio Community | Full-featured C# IDE | https://visualstudio.microsoft.com/vs/community/ |
| VS Code | Lightweight code editor | https://code.visualstudio.com/ |
| C# Dev Kit | C# development support for VS Code | https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit |
| NuGet | .NET package and dependency manager | Included with .NET SDK |
| xUnit / NUnit | Unit testing frameworks | https://xunit.net/ / https://nunit.org/ |
| Git | Source control | https://git-scm.com/downloads |

### What does each tool do?

- **.NET SDK:** Provides C# compiler, .NET runtime, project templates and CLI.
- **Visual Studio:** IDE for creating, debugging, building and testing C# applications.
- **NuGet:** Downloads and manages external libraries.
- **xUnit / NUnit:** Frameworks for writing automated unit tests.
- **Git:** Tracks source code changes and supports collaboration.

## 1.2 Installation Steps

1. Download and install the .NET SDK.
2. Install Visual Studio Community.
3. During Visual Studio installation, select **.NET desktop development**.
4. Alternatively, install VS Code and the C# Dev Kit extension.
5. Install Git.

Verify installation using Command Prompt or PowerShell:

```powershell
dotnet --version
dotnet --list-sdks
dotnet --list-runtimes
git --version
```

Expected output will show installed SDK and runtime versions.

## 1.3 Create Your First C# Project

Open terminal and execute:

```powershell
mkdir CSharpProjects
cd CSharpProjects

dotnet new console -n EmployeeApp
cd EmployeeApp
```

This creates a console application.

### Project Structure

```text
EmployeeApp/
│
├── EmployeeApp.csproj
├── Program.cs
│
├── bin/
│   └── Debug/
│       └── netX.X/
│
└── obj/
```

- `EmployeeApp.csproj`: Project configuration and dependencies.
- `Program.cs`: Application entry point.
- `bin`: Compiled output.
- `obj`: Intermediate build files.

## 1.4 Write Sample Code

Open `Program.cs`:

```csharp
using System;

public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }

    public Employee(int id, string name)
    {
        Id = id;
        Name = name;
    }

    public void Display()
    {
        Console.WriteLine($"{Id} - {Name}");
    }
}

class Program
{
    static void Main()
    {
        Employee emp = new Employee(1, "John");
        emp.Display();
    }
}
```

## 1.5 Compile and Run

| Operation | Command |
|---|---|
| Restore dependencies | `dotnet restore` |
| Compile / Build | `dotnet build` |
| Run application | `dotnet run` |
| Build Release | `dotnet build -c Release` |
| Run Release | `dotnet run -c Release` |
| Clean build output | `dotnet clean` |
| Publish application | `dotnet publish -c Release` |

Expected output:

```text
1 - John
```

### Where is the compiled application?

```text
bin/
  Debug/
    netX.X/
      EmployeeApp.dll
      EmployeeApp.exe (if generated for the target)
```

The actual output depends on the target framework and publishing configuration.

## 1.6 Create a Unit Test Project – xUnit

Go back to the parent folder:

```powershell
cd ..
```

Create a solution and test project:

```powershell
dotnet new sln -n EmployeeSolution

dotnet sln EmployeeSolution.sln add EmployeeApp/EmployeeApp.csproj

dotnet new xunit -n EmployeeApp.Tests

dotnet sln EmployeeSolution.sln add EmployeeApp.Tests/EmployeeApp.Tests.csproj

dotnet add EmployeeApp.Tests/EmployeeApp.Tests.csproj reference EmployeeApp/EmployeeApp.csproj
```

### Test Project Structure

```text
EmployeeSolution/
│
├── EmployeeSolution.sln
│
├── EmployeeApp/
│   ├── EmployeeApp.csproj
│   └── Program.cs
│
└── EmployeeApp.Tests/
    ├── EmployeeApp.Tests.csproj
    └── UnitTest1.cs
```

### Write Unit Test

Open `UnitTest1.cs`:

```csharp
using Xunit;

public class EmployeeTests
{
    [Fact]
    public void Employee_ShouldHaveCorrectName()
    {
        Employee emp = new Employee(1, "John");

        Assert.Equal("John", emp.Name);
    }
}
```

### Run Unit Tests

```powershell
dotnet restore
dotnet test
```

Other useful commands:

```powershell
dotnet test --verbosity normal
dotnet test --filter "FullyQualifiedName~EmployeeTests"
dotnet test -c Release
```

### Important NuGet Packages

| Package | Purpose |
|---|---|
| xunit | Unit testing |
| xunit.runner.visualstudio | Visual Studio test discovery |
| Microsoft.NET.Test.Sdk | Test execution infrastructure |
| Moq | Mocking dependencies |
| FluentAssertions | Readable assertions |
| coverlet.collector | Code coverage |

---

# 2. Java Development Environment

## 2.1 Required Software

| Software | Purpose | Download |
|---|---|---|
| JDK | Java compiler and runtime | https://adoptium.net/ |
| Apache Maven | Build and dependency management | https://maven.apache.org/download.cgi |
| Eclipse IDE | Java development environment | https://www.eclipse.org/downloads/ |
| VS Code | Alternative Java editor | https://code.visualstudio.com/ |
| Extension Pack for Java | Java support for VS Code | VS Code Extensions |
| JUnit 5 | Unit testing framework | https://junit.org/junit5/ |
| Git | Source control | https://git-scm.com/downloads |

### What does each tool do?

- **JDK:** Contains Java compiler (`javac`), Java launcher and development libraries.
- **JRE:** Runtime components needed to execute Java applications; modern JDK distributions include the runtime.
- **Maven:** Manages dependencies, compiles code, runs tests and packages applications.
- **Eclipse:** IDE for Java development.
- **JUnit:** Framework for writing and running automated tests.
- **Git:** Source control.

## 2.2 Installation Steps

### Step 1: Install JDK

Download a JDK distribution such as Eclipse Temurin.

Install JDK 21 or another supported LTS version.

Set environment variables:

```text
JAVA_HOME = C:\Program Files\Eclipse Adoptium\jdk-21...

PATH = %JAVA_HOME%\bin
```

Verify:

```powershell
java -version
javac -version
```

### Step 2: Install Maven

1. Download Apache Maven binary ZIP.
2. Extract to a folder, for example:

```text
C:\Tools\apache-maven
```

3. Configure environment variables:

```text
MAVEN_HOME = C:\Tools\apache-maven
```

Add to PATH:

```text
%MAVEN_HOME%\bin
```

Verify:

```powershell
mvn -version
```

Expected output includes:

- Maven version
- Java version
- Java home
- Operating system

### Step 3: Install Eclipse

1. Download Eclipse Installer.
2. Select Eclipse IDE for Java Developers.
3. Select workspace location.
4. Start Eclipse.

Recommended workspace:

```text
C:\Users\<YourUser>\eclipse-workspace
```

## 2.3 Create a Java Maven Project in Eclipse

1. Open Eclipse.
2. Select File → New → Maven Project.
3. Select Create a simple project.
4. Enter project details:

| Field | Value |
|---|---|
| Group Id | `com.example` |
| Artifact Id | `EmployeeApp` |
| Version | `1.0.0` |
| Packaging | `jar` |

5. Click Finish.

### Project Structure

```text
EmployeeApp/
│
├── pom.xml
│
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/example/
    │   │       └── Employee.java
    │   │
    │   └── resources/
    │
    └── test/
        ├── java/
        │   └── com/example/
        │       └── EmployeeTest.java
        │
        └── resources/
```

### Important Maven Directories

| Directory | Purpose |
|---|---|
| `src/main/java` | Application source code |
| `src/main/resources` | Application configuration and resources |
| `src/test/java` | Unit test source code |
| `src/test/resources` | Test resources |
| `target` | Compiled classes, test reports and JAR output |
| `pom.xml` | Project configuration and dependencies |

## 2.4 Configure Maven – pom.xml

Open `pom.xml` and configure:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>EmployeeApp</artifactId>
    <version>1.0.0</version>

    <properties>
        <maven.compiler.release>21</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <junit.version>5.11.4</junit.version>
    </properties>

    <dependencies>

        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>

    </dependencies>

    <build>
        <plugins>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.13.0</version>
            </plugin>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.5.2</version>
            </plugin>

        </plugins>
    </build>

</project>
```

Note: This example targets JDK 21. Adjust the compiler release if using a different JDK version.

## 2.5 Write Java Application

Create `Employee.java`:

```java
package com.example;

public class Employee {

    private int id;
    private String name;

    public Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public void display() {
        System.out.println(id + " - " + name);
    }
}
```

Create `Main.java`:

```java
package com.example;

public class Main {

    public static void main(String[] args) {

        Employee emp = new Employee(1, "John");

        emp.display();
    }
}
```

## 2.6 Compile and Run Java Project

Open terminal in the project directory.

| Operation | Maven Command |
|---|---|
| Download dependencies | `mvn dependency:resolve` |
| Compile | `mvn compile` |
| Run tests | `mvn test` |
| Package JAR | `mvn package` |
| Clean output | `mvn clean` |
| Clean and build | `mvn clean package` |
| Install in local Maven repository | `mvn install` |

To execute the application:

```powershell
mvn exec:java -Dexec.mainClass="com.example.Main"
```

This command requires the Maven Exec Plugin. Alternatively, run `Main.java` directly from Eclipse using Run As → Java Application.

Expected output:

```text
1 - John
```

### Where is the compiled Java output?

```text
EmployeeApp/
│
└── target/
    ├── classes/
    │   └── com/example/
    │       ├── Employee.class
    │       └── Main.class
    │
    ├── test-classes/
    │
    ├── surefire-reports/
    │
    └── EmployeeApp-1.0.0.jar
```

- `.java` files are source code.
- `.class` files are compiled Java bytecode.
- `.jar` is the packaged application archive.

## 2.7 Run JUnit Tests

Create `EmployeeTest.java` under:

```text
src/test/java/com/example/EmployeeTest.java
```

Example:

```java
package com.example;

import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class EmployeeTest {

    @Test
    void shouldReturnEmployeeName() {

        Employee emp = new Employee(1, "John");

        assertEquals("John", emp.getName());
    }

    @Test
    void shouldReturnEmployeeId() {

        Employee emp = new Employee(1, "John");

        assertEquals(1, emp.getId());
    }
}
```

Run:

```powershell
mvn test
```

Expected result:

```text
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

### Run Tests in Eclipse

1. Right-click `EmployeeTest.java`.
2. Select Run As.
3. Select JUnit Test.
4. View test results in the JUnit window.

### Important Maven Commands

```powershell
mvn clean
mvn compile
mvn test
mvn package
mvn install
mvn clean test
mvn clean package
mvn dependency:tree
mvn dependency:resolve
```

### Important Maven Dependencies

| Dependency | Purpose |
|---|---|
| JUnit Jupiter | Unit testing |
| Mockito | Mocking dependencies |
| Spring Boot Starter Test | Spring Boot testing |
| AssertJ | Fluent assertions |
| JaCoCo | Code coverage |
| Logback | Logging |

---

# 3. Python Development Environment

## 3.1 Required Software

| Software | Purpose | Download |
|---|---|---|
| Python | Python interpreter and runtime | https://www.python.org/downloads/ |
| pip | Python package manager | Included with standard Python installations |
| venv | Virtual environment management | Included with Python |
| VS Code | Code editor / IDE | https://code.visualstudio.com/ |
| Python Extension | Python support in VS Code | VS Code Extensions |
| pytest | Unit testing framework | https://pytest.org/ |
| Git | Source control | https://git-scm.com/downloads |

### What does each tool do?

- **Python:** Executes Python source code.
- **pip:** Installs and manages Python packages.
- **venv:** Creates isolated environments for individual projects.
- **VS Code:** Provides editing, debugging and terminal support.
- **pytest:** Executes automated tests.
- **Git:** Source control.

## 3.2 Installation Steps

1. Download Python from python.org.
2. During installation, enable Add Python to PATH.
3. Install VS Code.
4. Open Extensions.
5. Install the Python extension by Microsoft.
6. Install Git.

Verify:

```powershell
python --version
pip --version
py --version
git --version
```

If `python` does not work, try:

```powershell
py --version
```

## 3.3 Create a Python Project

Open terminal:

```powershell
mkdir PythonProjects
cd PythonProjects

mkdir EmployeeApp
cd EmployeeApp
```

Create a virtual environment:

```powershell
python -m venv .venv
```

Activate:

```powershell
.venv\Scripts\activate
```

Install pytest:

```powershell
python -m pip install pytest
```

### Project Structure

```text
EmployeeApp/
│
├── .venv/
│
├── employee.py
├── main.py
│
├── tests/
│   └── test_employee.py
│
└── requirements.txt
```

## 3.4 Write Python Application

Create `employee.py`:

```python
class Employee:

    def __init__(self, id, name):
        self.id = id
        self.name = name

    def display(self):
        print(f"{self.id} - {self.name}")
```

Create `main.py`:

```python
from employee import Employee

def main():

    emp = Employee(1, "John")

    emp.display()

if __name__ == "__main__":
    main()
```

## 3.5 Compile and Run Python

Python is generally executed by the Python interpreter. It does not require a separate build step for normal scripts.

| Operation | Command |
|---|---|
| Check version | `python --version` |
| Run application | `python main.py` |
| Compile to bytecode | `python -m py_compile main.py` |
| Compile all files | `python -m compileall .` |
| Install package | `python -m pip install package-name` |
| List packages | `python -m pip list` |
| Save dependencies | `python -m pip freeze > requirements.txt` |
| Install dependencies | `python -m pip install -r requirements.txt` |

Run:

```powershell
python main.py
```

Expected output:

```text
1 - John
```

### Where is the compiled output?

Python can generate bytecode cache files:

```text
__pycache__/
    employee.cpython-3XX.pyc
    main.cpython-3XX.pyc
```

These are implementation-specific cached bytecode files, not standalone executables.

## 3.6 Write Unit Tests Using pytest

Create:

```text
tests/test_employee.py
```

Example:

```python
from employee import Employee

def test_employee_name():

    emp = Employee(1, "John")

    assert emp.name == "John"


def test_employee_id():

    emp = Employee(1, "John")

    assert emp.id == 1
```

Run tests:

```powershell
python -m pytest
```

Run with detailed output:

```powershell
python -m pytest -v
```

Run a specific file:

```powershell
python -m pytest tests/test_employee.py
```

Run a specific test:

```powershell
python -m pytest -k employee_name
```

### Expected Output

```text
============================= test session starts =============================
tests/test_employee.py ..                                             [100%]

============================== 2 passed =======================================
```

### Important Python Packages

| Package | Purpose |
|---|---|
| pytest | Unit testing |
| pytest-cov | Code coverage |
| requests | HTTP requests |
| Flask | Web framework |
| Django | Web framework |
| FastAPI | REST API development |
| SQLAlchemy | Database ORM |
| Pydantic | Data validation |
| pandas | Data processing |
| black | Code formatting |
| ruff | Linting |

## 3.7 Deactivate Virtual Environment

```powershell
deactivate
```

Remember: Create a separate virtual environment for each Python project.

---

# 4. JavaScript Development Environment

## 4.1 Required Software

| Software | Purpose | Download |
|---|---|---|
| Node.js | JavaScript runtime | https://nodejs.org/ |
| npm | Package manager | Included with Node.js |
| VS Code | Code editor | https://code.visualstudio.com/ |
| Jest | Unit testing framework | https://jestjs.io/ |
| Git | Source control | https://git-scm.com/downloads |
| Chrome / Edge | Browser and developer tools | Browser websites |

### What does each tool do?

- **JavaScript:** Programming language used for web and server-side applications.
- **Node.js:** Runtime to execute JavaScript outside the browser.
- **npm:** Downloads and manages JavaScript packages.
- **VS Code:** IDE/editor.
- **Jest:** Unit testing framework.
- **Git:** Source control.

## 4.2 Installation Steps

1. Download the Node.js LTS version.
2. Install using the default installer options.
3. Install VS Code.
4. Install Git.
5. Open terminal and verify:

```powershell
node --version
npm --version
git --version
```

Node.js installation includes npm.

## 4.3 Create a JavaScript Project

```powershell
mkdir JavaScriptProjects
cd JavaScriptProjects

mkdir EmployeeApp
cd EmployeeApp

npm init -y
```

`npm init -y` creates `package.json`.

### Project Structure

```text
EmployeeApp/
│
├── package.json
├── employee.js
├── main.js
│
└── tests/
    └── employee.test.js
```

## 4.4 Write JavaScript Application

Create `employee.js`:

```javascript
class Employee {

    constructor(id, name) {
        this.id = id;
        this.name = name;
    }

    display() {
        console.log(`${this.id} - ${this.name}`);
    }
}

module.exports = Employee;
```

Create `main.js`:

```javascript
const Employee = require("./employee");

const emp = new Employee(1, "John");

emp.display();
```

This example uses CommonJS modules.

## 4.5 Run JavaScript Application

JavaScript does not require a separate compilation step in a normal Node.js project.

| Operation | Command |
|---|---|
| Check Node.js | `node --version` |
| Initialize project | `npm init -y` |
| Run application | `node main.js` |
| Install package | `npm install package-name` |
| Install development package | `npm install --save-dev package-name` |
| List dependencies | `npm list` |
| Remove package | `npm uninstall package-name` |
| Run npm script | `npm run script-name` |

Run:

```powershell
node main.js
```

Expected output:

```text
1 - John
```

### Compiled Output

Plain JavaScript does not normally generate compiled class files.

The Node.js runtime executes the JavaScript code. Some projects use bundlers or transpilers to generate distribution files.

## 4.6 Configure Unit Testing Using Node.js Test Runner

Node.js includes a built-in test runner. This is a simple way to get started without installing another testing framework.

Create `employee.test.js` inside `tests`:

```javascript
const test = require("node:test");
const assert = require("node:assert/strict");

const Employee = require("../employee");

test("Employee should have correct name", () => {

    const emp = new Employee(1, "John");

    assert.equal(emp.name, "John");
});

test("Employee should have correct ID", () => {

    const emp = new Employee(1, "John");

    assert.equal(emp.id, 1);
});
```

Update `package.json`:

```json
{
  "name": "employee-app",
  "version": "1.0.0",
  "description": "Employee sample application",
  "main": "main.js",
  "scripts": {
    "start": "node main.js",
    "test": "node --test"
  }
}
```

Run tests:

```powershell
npm test
```

Run application:

```powershell
npm start
```

### Alternative – Jest

If you want a dedicated testing framework:

```powershell
npm install --save-dev jest
```

Update the test script:

```json
"scripts": {
    "test": "jest"
}
```

Jest example:

```javascript
const Employee = require("./employee");

test("Employee should have correct name", () => {

    const emp = new Employee(1, "John");

    expect(emp.name).toBe("John");
});
```

Run:

```powershell
npm test
```

### Important JavaScript Packages

| Package | Purpose |
|---|---|
| Jest | Unit testing |
| Vitest | Unit testing |
| Mocha | Testing framework |
| Chai | Assertions |
| Sinon | Mocking and spies |
| Express | REST API development |
| Axios | HTTP client |
| React | Frontend development |
| Playwright | Browser automation |
| ESLint | Code linting |
| Prettier | Code formatting |

---

# 5. TypeScript Development Environment

## 5.1 Required Software

| Software | Purpose | Download |
|---|---|---|
| Node.js | JavaScript runtime | https://nodejs.org/ |
| npm | Package manager | Included with Node.js |
| TypeScript | TypeScript compiler | https://www.typescriptlang.org/ |
| VS Code | IDE / Editor | https://code.visualstudio.com/ |
| Vitest / Jest | Unit testing | https://vitest.dev/ |
| Git | Source control | https://git-scm.com/downloads |

### What does each tool do?

- **TypeScript:** Adds static typing and additional language features to JavaScript.
- **Node.js:** Executes the generated JavaScript.
- **npm:** Manages packages and dependencies.
- **TypeScript Compiler (tsc):** Converts TypeScript into JavaScript.
- **Vitest / Jest:** Executes unit tests.
- **VS Code:** Provides TypeScript editing and debugging support.

## 5.2 Installation Steps

1. Install Node.js LTS.
2. Install VS Code.
3. Install the TypeScript extension if needed.
4. Install Git.

Verify:

```powershell
node --version
npm --version
```

Create a project folder:

```powershell
mkdir TypeScriptProjects
cd TypeScriptProjects

mkdir EmployeeApp
cd EmployeeApp

npm init -y
```

Install TypeScript:

```powershell
npm install --save-dev typescript
```

## 5.3 Create TypeScript Configuration

Create the TypeScript configuration file:

```powershell
npx tsc --init
```

Update `tsconfig.json` with a basic configuration:

```json
{
    "compilerOptions": {
        "target": "ES2022",
        "module": "CommonJS",
        "rootDir": "./src",
        "outDir": "./dist",
        "strict": true,
        "esModuleInterop": true,
        "skipLibCheck": true
    },
    "include": ["src/**/*.ts"]
}
```

### Project Structure

```text
EmployeeApp/
│
├── package.json
├── package-lock.json
├── tsconfig.json
│
├── src/
│   ├── employee.ts
│   └── main.ts
│
├── dist/
│   ├── employee.js
│   └── main.js
│
└── tests/
    └── employee.test.ts
```

## 5.4 Write TypeScript Application

Create `src/employee.ts`:

```typescript
export class Employee {

    constructor(
        public id: number,
        public name: string
    ) {}

    display(): void {
        console.log(`${this.id} - ${this.name}`);
    }
}
```

Create `src/main.ts`:

```typescript
import { Employee } from "./employee";

const emp = new Employee(1, "John");

emp.display();
```

## 5.5 Compile and Run TypeScript

| Operation | Command |
|---|---|
| Compile TypeScript | `npx tsc` |
| Compile and watch changes | `npx tsc --watch` |
| Compile with configuration | `npx tsc -p tsconfig.json` |
| Run compiled JavaScript | `node dist/main.js` |
| Install dependencies | `npm install` |
| Install package | `npm install package-name` |
| Install development package | `npm install --save-dev package-name` |

Compile:

```powershell
npx tsc
```

This generates JavaScript files in the `dist` folder.

Run:

```powershell
node dist/main.js
```

Expected output:

```text
1 - John
```

### TypeScript Compilation Flow

```text
main.ts + employee.ts
          |
          v
    TypeScript Compiler
          |
          v
       JavaScript
          |
          v
        Node.js
          |
          v
       Application
```

Important: TypeScript itself is not executed directly by Node.js in this standard workflow. It is compiled into JavaScript first.

## 5.6 Configure Unit Testing Using Vitest

Install Vitest:

```powershell
npm install --save-dev vitest
```

Create `tests/employee.test.ts`:

```typescript
import { describe, it, expect } from "vitest";
import { Employee } from "../src/employee";

describe("Employee Tests", () => {

    it("should have correct name", () => {

        const emp = new Employee(1, "John");

        expect(emp.name).toBe("John");
    });

    it("should have correct ID", () => {

        const emp = new Employee(1, "John");

        expect(emp.id).toBe(1);
    });
});
```

Update `package.json`:

```json
{
    "scripts": {
        "build": "tsc",
        "start": "node dist/main.js",
        "test": "vitest run",
        "test:watch": "vitest"
    }
}
```

Run tests:

```powershell
npm test
```

Run tests in watch mode:

```powershell
npm run test:watch
```

Build:

```powershell
npm run build
```

Run:

```powershell
npm start
```

### Important TypeScript Packages

| Package | Purpose |
|---|---|
| typescript | TypeScript compiler |
| vitest | Unit testing |
| jest | Unit testing |
| ts-jest | Jest TypeScript integration |
| ts-node | Execute TypeScript in Node.js environments |
| tsx | Execute TypeScript scripts |
| ESLint | Linting |
| Prettier | Code formatting |
| Zod | Runtime data validation |
| Express | REST API development |
| NestJS | Backend framework |
| React | Frontend framework |

---

# 6. Overall Development Environment Comparison

This table summarizes the tools required across the five languages.

| Development Component | C# | Java | Python | JavaScript | TypeScript |
|---|---|---|---|---|---|
| Language | C# | Java | Python | JavaScript | TypeScript |
| SDK / Runtime | .NET SDK | JDK | Python | Node.js / Browser | Node.js + TypeScript |
| Compiler | Roslyn / C# compiler | javac | Python bytecode compiler | No separate compiler normally | tsc |
| Build Tool | dotnet CLI / MSBuild | Maven / Gradle | Usually no build tool required | npm scripts / bundlers | npm scripts / tsc |
| Package Manager | NuGet | Maven | pip | npm | npm |
| IDE | Visual Studio / VS Code | Eclipse / IntelliJ / VS Code | VS Code / PyCharm | VS Code | VS Code |
| Unit Test | xUnit / NUnit | JUnit | pytest | Jest / Node Test Runner | Vitest / Jest |
| Mocking | Moq | Mockito | unittest.mock | Jest / Sinon | Vitest / Jest |
| Code Coverage | Coverlet | JaCoCo | pytest-cov | Jest coverage | Vitest coverage |
| Source Control | Git | Git | Git | Git | Git |
| Compiled Output | DLL / EXE | CLASS / JAR | PYC cache | Usually none | JS |
| Execution | .NET Runtime | JVM | Python Runtime | JS Engine | JS Engine |

---

# 7. Common Development Workflow

The following workflow applies to all five languages, although the exact commands differ.

```text
1. Install Development Tools
          |
          v
2. Create Project
          |
          v
3. Configure Dependencies
          |
          v
4. Write Application Code
          |
          v
5. Compile / Build
          |
          v
6. Execute Application
          |
          v
7. Write Unit Tests
          |
          v
8. Execute Unit Tests
          |
          v
9. Debug and Fix Issues
          |
          v
10. Commit and Push to GitHub
```

## 7.1 Command Comparison – Build, Run and Test

| Operation | C# | Java | Python | JavaScript | TypeScript |
|---|---|---|---|---|---|
| Create Project | `dotnet new console` | Maven / Eclipse | Create folder | `npm init -y` | `npm init -y` |
| Restore Dependencies | `dotnet restore` | `mvn dependency:resolve` | `pip install -r requirements.txt` | `npm install` | `npm install` |
| Compile / Build | `dotnet build` | `mvn compile` | `python -m py_compile` | Not normally required | `npx tsc` |
| Run | `dotnet run` | `mvn exec:java` | `python main.py` | `node main.js` | `node dist/main.js` |
| Run Tests | `dotnet test` | `mvn test` | `python -m pytest` | `npm test` | `npm test` |
| Clean | `dotnet clean` | `mvn clean` | Remove `__pycache__` if needed | Remove generated build output | Remove `dist` |
| Package | `dotnet publish` | `mvn package` | Packaging tool if needed | Bundler / packaging tool | `npm run build` |

---

# 8. Git and GitHub – Common Commands

Git is independent of the programming language.

Initialize a repository:

```powershell
git init
```

Check status:

```powershell
git status
```

Add files:

```powershell
git add .
```

Commit:

```powershell
git commit -m "Initial project implementation"
```

Add remote repository:

```powershell
git remote add origin https://github.com/USERNAME/REPOSITORY.git
```

Push to GitHub:

```powershell
git branch -M main
git push -u origin main
```

Pull latest changes:

```powershell
git pull origin main
```

## 8.1 Recommended .gitignore

### C#

```gitignore
bin/
obj/
.vs/
*.user
```

### Java / Maven

```gitignore
target/
.classpath
.project
.settings/
*.class
```

### Python

```gitignore
.venv/
__pycache__/
*.pyc
.pytest_cache/
.coverage
```

### JavaScript / TypeScript

```gitignore
node_modules/
dist/
coverage/
.env
```

Never commit passwords, API keys, access tokens or other secrets.

---

# 9. Common Troubleshooting

| Problem | Language | Solution |
|---|---|---|
| `dotnet` is not recognized | C# | Install .NET SDK and restart terminal |
| `mvn` is not recognized | Java | Configure Maven PATH and MAVEN_HOME |
| `java` is not recognized | Java | Configure JAVA_HOME and PATH |
| `javac` is not recognized | Java | Install JDK, not just a runtime |
| `org.junit cannot be resolved` | Java | Add JUnit dependency and update Maven project |
| `org.springframework cannot be resolved` | Java | Add Spring Boot dependencies and refresh Maven |
| `python` is not recognized | Python | Install Python and enable PATH |
| `No module named pytest` | Python | Activate virtual environment and install pytest |
| `npm` is not recognized | JavaScript / TypeScript | Install Node.js and restart terminal |
| `Cannot find module` | JavaScript | Install dependencies and verify import path |
| `tsc` is not recognized | TypeScript | Use `npx tsc` or install TypeScript |
| TypeScript output not found | TypeScript | Run `npx tsc` and verify `outDir` |
| Test not discovered | All | Check test naming, framework dependencies and test runner configuration |

### Java – Maven Dependency Refresh in Eclipse

If Maven dependencies are not resolved:

1. Right-click project.
2. Select Maven.
3. Select Update Project.
4. Check Force Update of Snapshots/Releases if required.
5. Click OK.
6. Wait for Maven to download dependencies.

### VS Code – Python Interpreter

1. Open the project.
2. Press `Ctrl + Shift + P`.
3. Select Python: Select Interpreter.
4. Select the project's `.venv` interpreter.

### VS Code – TypeScript

1. Open the project folder.
2. Ensure `node_modules` is installed.
3. Run `npx tsc`.
4. Check `tsconfig.json` for compiler configuration.

---

# 10. Recommended Practice Projects

Use the same project requirements in all five languages to understand syntax and architectural differences.

| Project | Concepts to Practice |
|---|---|
| Employee Management | Classes, objects, inheritance, collections |
| Calculator | Methods, operators, unit testing |
| DataChannel Application | REST APIs, DTOs, dependency injection |
| File Upload Application | File handling, streams, validation |
| Employee Repository | Generics, interfaces, database |
| Notification Service | Async programming, events, callbacks |
| PubSub Application | Messaging, asynchronous processing |
| REST API Client | HTTP requests, JSON, error handling |

## 10.1 Suggested GitHub Repository Structure

```text
MultiLanguageLearning/
│
├── README.md
│
├── CSharp/
│   ├── EmployeeApp/
│   ├── Calculator/
│   └── EmployeeApp.Tests/
│
├── Java/
│   ├── EmployeeApp/
│   └── Calculator/
│
├── Python/
│   ├── EmployeeApp/
│   └── Calculator/
│
├── JavaScript/
│   ├── EmployeeApp/
│   └── Calculator/
│
└── TypeScript/
    ├── EmployeeApp/
    └── Calculator/
```

## 10.2 Learning Checklist

- [ ] Install all five development environments.
- [ ] Create a basic console project in each language.
- [ ] Create Employee class in each language.
- [ ] Implement constructors and methods.
- [ ] Implement inheritance and interfaces.
- [ ] Implement generic classes and methods.
- [ ] Work with collections and LINQ / Streams / Array methods.
- [ ] Implement exception handling.
- [ ] Implement asynchronous programming.
- [ ] Write unit tests.
- [ ] Execute tests from the terminal.
- [ ] Debug applications using the IDE.
- [ ] Upload projects to GitHub.
- [ ] Build a REST API in each language.

---

# 11. Official Documentation

| Technology | Official Documentation |
|---|---|
| .NET / C# | https://learn.microsoft.com/en-us/dotnet/ |
| Visual Studio | https://learn.microsoft.com/en-us/visualstudio/ |
| NuGet | https://learn.microsoft.com/en-us/nuget/ |
| xUnit | https://xunit.net/ |
| Java | https://docs.oracle.com/en/java/ |
| Maven | https://maven.apache.org/guides/ |
| Eclipse | https://help.eclipse.org/ |
| JUnit | https://junit.org/junit5/docs/current/user-guide/ |
| Python | https://docs.python.org/3/ |
| pip | https://pip.pypa.io/en/stable/ |
| pytest | https://docs.pytest.org/ |
| JavaScript | https://developer.mozilla.org/en-US/docs/Web/JavaScript |
| Node.js | https://nodejs.org/docs/latest/api/ |
| npm | https://docs.npmjs.com/ |
| TypeScript | https://www.typescriptlang.org/docs/ |
| Vitest | https://vitest.dev/ |
| Git | https://git-scm.com/doc |

---

**Final Recommendation**

For learning enterprise application development, use the following primary toolchains:

| Language | Recommended Setup |
|---|---|
| C# | .NET SDK + Visual Studio Community + NuGet + xUnit |
| Java | JDK + Maven + Eclipse + JUnit 5 |
| Python | Python + venv + pip + VS Code + pytest |
| JavaScript | Node.js LTS + npm + VS Code + Node Test Runner |
| TypeScript | Node.js LTS + npm + TypeScript + VS Code + Vitest |

Learn how to create, build, execute, test and debug a small project in each language before moving to frameworks such as ASP.NET Core, Spring Boot, Django, Express, React or Angular.