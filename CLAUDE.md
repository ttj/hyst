# CLAUDE.md - AI Assistant Guide for HyST

## Project Overview

**HyST** (Hybrid Source Transformation) is a source transformation and translation tool for hybrid automaton models. It converts between different hybrid system verification tool formats and performs model transformations.

- **Website**: http://www.verivital.com/hyst/
- **Repository**: https://github.com/verivital/hyst
- **Benchmarks**: https://github.com/verivital/hyst-benchmark
- **Primary Language**: Java (1.7 compatible)
- **Secondary Languages**: Python 2.7, MATLAB
- **Build System**: Apache Ant
- **License**: Apache 2.0 (with AFRL attribution)

### Core Purpose
HyST acts as a universal translator between hybrid system verification tools (Flow*, dReach, SpaceEx, HyCreate, etc.) while providing powerful model transformation capabilities.

## Repository Structure

```
/home/user/hyst/
├── src/                          # All source code
│   ├── java/                     # Java source code (~150 files)
│   │   └── com/verivital/hyst/   # Main package
│   │       ├── main/             # Entry point and GUI
│   │       ├── ir/               # Intermediate Representation
│   │       ├── printers/         # Output format generators (9 tools)
│   │       ├── passes/           # Transformation passes (18 total)
│   │       ├── generators/       # Model generators (7 generators)
│   │       ├── importer/         # Input parsers (SpaceEx, etc.)
│   │       ├── grammar/          # Expression parsing (ANTLR)
│   │       ├── python/           # Java-Python bridge
│   │       ├── matlab/           # MATLAB integration
│   │       └── junit/            # JUnit tests (12 test classes)
│   ├── hybridpy/                 # Python HyPy module for tool orchestration
│   ├── pythonbridge/             # Python utilities for optimization/simulation
│   ├── matlab/                   # MATLAB/Simulink integration (~36 .m files)
│   ├── tests/                    # Test infrastructure
│   │   ├── integration/          # Integration tests (15+ models)
│   │   └── unit/                 # Unit test models (20+ models)
│   ├── build.xml                 # Ant build configuration
│   └── Hyst.jar                  # Compiled output (generated)
├── examples/                     # Example models (16 projects)
│   ├── toy/                      # Simple examples
│   ├── heaterLygeros/            # Thermostat example
│   ├── vanderpol/                # Van der Pol oscillator
│   └── ...                       # Other benchmarks
├── doc/                          # Documentation
│   ├── transformation_passes/    # Pass documentation and examples
│   ├── model_generators/         # Generator documentation
│   └── presentations/            # Research presentations
├── lib/                          # External dependencies
│   ├── *.jar                     # Java libraries (ANTLR, args4j, etc.)
│   ├── win/x64/                  # Windows Z3 libraries
│   └── linux/x64/                # Linux Z3 libraries
├── README.md                     # Main user documentation
├── HystCodeFormat.xml            # Eclipse code formatting rules
├── Dockerfile                    # Docker container build
├── .travis.yml                   # CI/CD configuration
└── hyst                          # Shell wrapper script
```

## Key Architectural Components

### 1. Intermediate Representation (IR)

**Location**: `src/java/com/verivital/hyst/ir/`

The IR represents hybrid automata in a tool-agnostic format:

- **`Configuration`**: Complete hybrid automaton configuration
- **`Component`**: Automaton component (base or network)
- **`AutomatonSettings`**: Global settings (forbidden states, initial conditions, etc.)
- **`BaseComponent`**: Single hybrid automaton
  - **`AutomatonMode`**: Location/mode with invariants and flows
  - **`AutomatonTransition`**: Transitions with guards and resets
- **`NetworkComponent`**: Network of hybrid automata

### 2. Tool Printers (Output Formats)

**Location**: `src/java/com/verivital/hyst/printers/`

Printers convert IR to specific tool formats:

| Printer | Tool | File |
|---------|------|------|
| FlowstarPrinter | Flow* | FlowstarPrinter.java |
| DReachPrinter | dReach | DReachPrinter.java |
| SpaceExPrinter | SpaceEx | SpaceExPrinter.java |
| HyCreate2Printer | HyCreate2 | HyCreate2Printer.java |
| HyCompPrinter | HyComp | HyCompPrinter.java |
| SimulinkStateflowPrinter | Simulink/Stateflow | SimulinkStateflowPrinter.java |
| PySimPrinter | Python Simulator | PySimPrinter.java |
| HylaaPrinter | Hylaa | HylaaPrinter.java |
| PythonQBMCPrinter | Python QBMC | PythonQBMCPrinter.java |

**Base Class**: `ToolPrinter` with `DefaultExpressionPrinter` for expression translation.

### 3. Transformation Passes

**Location**: `src/java/com/verivital/hyst/passes/`

Transform models while preserving or abstracting semantics.

**Basic Passes** (`passes/basic/`):
- `AddIdentityResetPass` - Add identity resets to transitions
- `SimplifyExpressionsPass` - Simplify mathematical expressions
- `ShortenModeNamesPass` - Shorten location names
- `SubstituteConstantsPass` - Substitute constant values
- `RemoveDiscreteUnreachablePass` - Remove unreachable states
- `SplitDisjunctionGuardsPass` - Split disjunctive guards
- `TimeScalePass` - Time scaling transformation

**Complex Passes** (`passes/complex/`):
- `ContinuizationPass` - Convert discrete to continuous dynamics
- `FlattenAutomatonPass` - Flatten network automata
- `OrderReductionPass` - Order reduction abstraction
- `HybridizeMixedTriggeredPass` - Hybridization transformation
- `PseudoInvariantPass` - Generate pseudo-invariants

**Base Class**: `TransformationPass`

### 4. Model Generators

**Location**: `src/java/com/verivital/hyst/generators/`

Generate parameterized benchmark models:
- `NavigationGenerator` - Navigation benchmarks
- `DrivetrainGenerator` - Drivetrain models
- `BuildGenerator` - Building automation models
- `IntegralChainGenerator` - Integral chain models
- `SwitchedOscillatorGenerator` - Switched oscillators

**Base Class**: `ModelGenerator`

### 5. Importers

**Location**: `src/java/com/verivital/hyst/importer/`

- **`SpaceExImporter`**: Parse SpaceEx XML models
- **`TemplateImporter`**: Template-based import
- **`ConfigurationMaker`**: Create Configuration objects

### 6. Python Integration (HyPy)

**Location**: `src/hybridpy/hybridpy/`

HyPy orchestrates tools and provides simulation capabilities:

- **`hypy.py`**: Main engine for running tools
- **`hybrid_tool.py`**: Base interface for tool integration
- **`tool_*.py`**: Tool-specific implementations (flowstar, dreach, spaceex, etc.)
- **`pysim/`**: Python-based hybrid automaton simulator

**Java-Python Bridge**: `src/java/com/verivital/hyst/python/PythonBridge.java`

## Development Workflows

### Build System (Apache Ant)

**Build File**: `src/build.xml`

**Common Ant Targets**:

```bash
cd src/

# Complete build (compile + jar + test)
ant build

# Compile Java sources only
ant buildbin

# Create Hyst.jar
ant buildjar

# Clean build artifacts
ant clean

# Run all tests
ant test

# Run unit tests only
ant unit_test

# Run integration tests
ant integration_test

# Run Python tests
ant python_test

# Reformat code (requires Eclipse on PATH)
ant reformat

# Create release package
ant release
```

**Output**: `src/Hyst.jar` (also copied to `lib/Hyst.jar`)

### Running HyST

**Command-line Usage**:

```bash
# From src/ directory
java -jar Hyst.jar [options]

# Show help
java -jar Hyst.jar -help

# Convert SpaceEx model to Flow* format
java -jar Hyst.jar -i ../examples/toy/toy.xml -t flowstar "" -o output.model

# Apply transformation passes
java -jar Hyst.jar -i model.xml -passes "add_identity" -t flowstar "" -o output.model

# Generate a model
java -jar Hyst.jar -gen navigation "3 2" -t spaceex "" -o nav.xml

# GUI mode
java -jar Hyst.jar
```

**Shell Wrapper**: `/home/user/hyst/hyst` script for easier execution

### Testing Infrastructure

**Test Organization**:

1. **JUnit Tests**: `src/java/com/verivital/hyst/junit/*.java`
   - `SmallTest.java` - Basic functionality
   - `PrintersTest.java` - Printer tests
   - `PassTests.java` - Transformation pass tests
   - `GeneratorTests.java` - Model generator tests
   - Run with: `ant unit_test`

2. **Integration Tests**: `src/tests/integration/`
   - Python-based tests running tools on models
   - Run with: `ant integration_test`

3. **Python Tests**: `src/hybridpy/` and `src/pythonbridge/`
   - Uses Python unittest framework
   - Run with: `ant python_test`

**Running Tests**:

```bash
cd src/

# Run all tests (takes time, requires tools installed)
ant test

# Run Java unit tests only
ant unit_test

# Run specific test class
ant unit_test -Dtest.class=SmallTest
```

### Code Formatting

**Style Guide**: Eclipse code formatter (`HystCodeFormat.xml`)

**Auto-formatting**:
- Automatic during `ant build` if Eclipse is on PATH
- Eclipse save action (recommended for developers)

**Manual formatting**: `ant reformat`

## Coding Conventions

### Java Naming Conventions

- **Classes**: `CapitalizedCamelCase` (e.g., `FlowstarPrinter`)
- **Methods**: `lowercaseFirstCamelCase` (e.g., `printVars()`)
- **Constants**: `UPPER_SNAKE_CASE` (e.g., `MAX_ITERATIONS`)
- **Packages**: lowercase (e.g., `com.verivital.hyst.printers`)

### Code Quality Guidelines

From README.md developer section:

1. **Add tests** - At least one test per printer/pass
2. **Avoid duplicate code** - Extract common functionality to methods
3. **Use specific exceptions** - `AutomatonExportException` for printers, not `RuntimeException`
4. **Chain exceptions** - Pass old exception to new: `throw new AutomatonExportException("msg", e);`
5. **Use Hyst logging** - `Hyst.log()` or `Hyst.logDebug()` instead of `System.out.println()`
6. **Delete commented code** - Remove dead code before commits
7. **Meaningful names** - Clear variable and method names
8. **No tool references in other printers** - If copying a printer template, remove references to original tool
9. **Follow formatter** - Use HystCodeFormat.xml

### Expression Printing Pattern

When creating printers, extend `DefaultExpressionPrinter` and override operator names:

```java
public static class MyToolExpressionPrinter extends DefaultExpressionPrinter {
    public MyToolExpressionPrinter() {
        super();
        opNames.put(Operator.AND, "and");
        opNames.put(Operator.OR, "or");
        opNames.put(Operator.POW, "^");
    }
}
```

### Printer Structure Pattern

Typical printer structure (from DReachPrinter example):

```java
private void printProcedure() {
    printVars();
    printConstants();
    printModes();
    printInitialStates();
    printGoalStates();
}
```

Walk the IR data structure and print components in target format syntax.

## Common Development Tasks

### Adding a New Printer

1. **Copy template**: Copy existing printer (e.g., `FlowstarPrinter.java`)
2. **Rename class**: Follow naming convention (`MyToolPrinter`)
3. **Update printProcedure()**: Modify to match target tool syntax
4. **Create ExpressionPrinter**: Extend `DefaultExpressionPrinter` for expression translation
5. **Handle semantics differences**: Create transformation passes if needed
6. **Add tests**: Create JUnit test in `junit/PrintersTest.java`
7. **Update docs**: Document in code comments

**Register printer**: Add to printer registry in main Hyst class.

### Adding a New Transformation Pass

1. **Extend TransformationPass**: Create class extending `TransformationPass`
2. **Implement abstract methods**:
   - `getName()` - Pass name
   - `getDescription()` - Help text
   - `runTransformationPass()` - Transformation logic
3. **Modify Configuration**: Update `config.root` (the IR)
4. **Add tests**: Create test in `junit/PassTests.java`
5. **Document**: Add README in `doc/transformation_passes/`

**Example locations**:
- Basic: `src/java/com/verivital/hyst/passes/basic/`
- Complex: `src/java/com/verivital/hyst/passes/complex/`

### Adding a New Model Generator

1. **Extend ModelGenerator**: Create class extending `ModelGenerator`
2. **Implement abstract methods**:
   - `generate()` - Generate Configuration from parameters
3. **Add tests**: Create test in `junit/GeneratorTests.java`
4. **Document**: Add README in `doc/model_generators/`

**Location**: `src/java/com/verivital/hyst/generators/`

### Working with IR

**Key IR Classes**:

```java
// Get the base component (single automaton)
BaseComponent ha = (BaseComponent) config.root;

// Iterate over modes
for (AutomatonMode mode : ha.modes.values()) {
    // mode.invariant - mode invariant
    // mode.flowDynamics - differential equations
}

// Iterate over transitions
for (AutomatonTransition trans : ha.transitions) {
    // trans.guard - transition guard
    // trans.reset - reset map
    // trans.from - source mode
    // trans.to - target mode
}

// Variables
ha.variables; // List of variable names
```

## Python Integration (HyPy)

### Setting Up HyPy

**Environment Variables**:

```bash
# Add hypy to Python path
export PYTHONPATH="${PYTHONPATH}:$HOME/repositories/hyst/src/hybridpy"

# Add tool paths to HYPYPATH
export HYPYPATH="$HOME/repositories/hyst/src" # Hyst.jar location
export HYPYPATH="${HYPYPATH}:$HOME/tools/flowstar-2.0.0"
export HYPYPATH="${HYPYPATH}:$HOME/tools/spaceex"
export HYPYPATH="${HYPYPATH}:$HOME/tools/dreach/bin"
```

**Python Dependencies**:
- Python 2.7 (required)
- scipy, numpy, matplotlib, sympy, cvxopt

### Using HyPy

**Basic usage**:

```python
import hybridpy.hypy as hypy

# Create engine for a tool
e = hypy.Engine('pysim')
e.set_input('path/to/model.xml')

# Run and produce plot
result = e.run(image_path="output.png")

if result['code'] == hypy.Engine.SUCCESS:
    print("Success!")
```

**Supported tools**: flowstar, spaceex, dreach, hycreate, pysim, hylaa

### Adding a Tool to HyPy

1. **Create tool file**: `src/hybridpy/hybridpy/tool_newtool.py`
2. **Extend HybridTool**: Implement abstract methods
   - `run_tool()` - Execute the tool
   - `make_image()` - Generate visualization
   - `parse_output()` - Parse results (optional)
3. **Register in hypy.py**: Add to TOOLS dictionary
4. **Test standalone**: Run `python tool_newtool.py model.xml output.png`

## Important Notes for AI Assistants

### File Paths and Locations

- **Working directory**: Typically `/home/user/hyst/src/` for builds
- **Root directory**: `/home/user/hyst/`
- **Build output**: `src/Hyst.jar` and `lib/Hyst.jar`
- **Java sources**: `src/java/com/verivital/hyst/`
- **Python sources**: `src/hybridpy/` and `src/pythonbridge/`
- **Tests**: `src/tests/` and `src/java/com/verivital/hyst/junit/`

### Technology Stack

**Required**:
- Java 1.7+ (JDK 7 or 8 recommended)
- Apache Ant (build automation)
- ANTLR 4.5.1 (parser generator)

**Optional**:
- Python 2.7 (for HyPy and some passes)
- MATLAB R2015a+ (for Simulink/Stateflow features)
- Z3 SMT solver (for constraint solving)
- External tools (Flow*, SpaceEx, dReach, etc.)

### Git Workflow

**Workflow Type**: Forking repository workflow

1. Fork https://github.com/verivital/hyst
2. Commit changes to your fork
3. Push changes
4. Issue pull request for review

**Pull Request Checklist** (from PULL_REQUEST_TEMPLATE.md):
- All unit and regression tests pass (`ant test`)
- New features have tests in JUnit suite
- Code is clean (no debug prints, dead code)

**Issue Checklist** (from ISSUE_TEMPLATE.md):
- Using latest version
- Have reproducible test case
- Test is minimal

### Expression Grammar

**Grammar File**: `src/java/com/verivital/hyst/grammar/antlr/HystExpression.g4`

- ANTLR 4 grammar for hybrid automaton expressions
- Regenerate with: `ant antlr_generate`
- Generated files in same directory (don't edit manually)

### Platform-Specific Considerations

**Windows vs Linux**:
- Z3 libraries in `lib/win/x64/` vs `lib/linux/x64/`
- Linux requires `LD_LIBRARY_PATH` for Z3 JNI
- Build.xml detects platform automatically

**Running Z3 on Linux**:
```bash
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:../lib/linux/x64/
java -jar Hyst.jar ...
```

### Docker Support

**Dockerfile**: `/home/user/hyst/Dockerfile`

Provides complete environment with:
- Java JDK
- Python 2.7 + dependencies
- External tools (Flow*, SpaceEx, Hylaa)
- Build tools

### CI/CD

**Travis CI**: `.travis.yml` - Automated testing on commits

### Typical Data Flow

```
Input (SpaceEx XML)
        ↓
SpaceExImporter → Configuration (IR)
        ↓
TransformationPasses (optional)
        ↓
ToolPrinter → Output (Flow*, dReach, etc.)
        ↓
HyPy → Run External Tool → Results/Plots
```

### Common Pitfalls

1. **Wrong working directory**: Build commands expect `src/` directory
2. **Missing dependencies**: Check `lib/` for required JARs
3. **Python version**: HyPy requires Python 2.7 (not Python 3)
4. **HYPYPATH not set**: Integration tests fail without proper HYPYPATH
5. **Eclipse not found**: Code won't auto-reformat during build
6. **Z3 library path**: Linux needs LD_LIBRARY_PATH for Z3
7. **MATLAB license**: MATLAB features require valid license

### Quick Reference Commands

```bash
# Build project
cd /home/user/hyst/src && ant build

# Run all tests
cd /home/user/hyst/src && ant test

# Run HyST
cd /home/user/hyst/src && java -jar Hyst.jar -help

# Convert model
cd /home/user/hyst/src && java -jar Hyst.jar \
  -i ../examples/toy/toy.xml -t flowstar "" -o toy.model

# Run integration tests
cd /home/user/hyst/src/tests/integration && python run_tests.py
```

### Key Files to Reference

- **Main documentation**: `/home/user/hyst/README.md`
- **Build configuration**: `/home/user/hyst/src/build.xml`
- **Code style**: `/home/user/hyst/HystCodeFormat.xml`
- **License**: `/home/user/hyst/LICENSE`
- **Contributors**: `/home/user/hyst/CONTRIBUTORS`

### When Making Changes

1. **Read existing code**: Understand patterns before implementing
2. **Follow conventions**: Use existing code as templates
3. **Test thoroughly**: Add unit tests and integration tests
4. **Document**: Update relevant READMEs and comments
5. **Run formatter**: `ant reformat` or Eclipse save actions
6. **Run tests**: `ant test` before committing
7. **Clean commits**: Remove debug code and dead code

## Project Context

**Research Project**: HyST is an academic research tool with publications at HSCC, RTSS, FM, and STTT.

**Primary Contributors**:
- Stanley Bak
- Sergiy Bogomolov
- Taylor T. Johnson
- Christian Schilling
- Luan Viet Nguyen

**Funding**: Developed with Air Force Research Laboratory (AFRL) funding, approved for public release.

**Use Cases**:
- Benchmark translation for ARCH workshop
- Model transformation for verification
- Tool comparison and evaluation
- Research on hybrid systems

## Additional Resources

- **HyST Website**: http://www.verivital.com/hyst/
- **Benchmarks**: https://github.com/verivital/hyst-benchmark
- **ARCH Workshop**: https://cps-vo.org/group/ARCH/benchmarks
- **Primary Paper**: Bak et al., HSCC 2015
- **Tool Paper**: Bak et al., STTT 2017

---

**Last Updated**: 2025-11-17
**HyST Version**: 1.6+
**For questions or issues**: https://github.com/verivital/hyst/issues
