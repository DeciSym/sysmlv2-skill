# SysML v2 Syntax Reference

Complete syntax rules for SysML v2 textual notation.

Every example below validates with `validate-sysml` as written.

## Table of Contents

- [Import Statements](#import-statements)
- [Package Declarations](#package-declarations)
- [Type Definitions](#type-definitions)
- [Specialization and Typing](#specialization-and-typing)
- [Multiplicity](#multiplicity)
- [Documentation](#documentation)
- [Composition vs Reference](#composition-vs-reference)
- [Value Assignment](#value-assignment)
- [Connections](#connections)
- [Constraints](#constraints)
- [Enumerations](#enumerations)
- [Naming Conventions](#naming-conventions)
- [Standard Library Types](#standard-library-types)
- [Complete Example](#complete-example)
- [Reference](#reference)

## Import Statements

**CRITICAL: Visibility modifier is required**

```sysml
package MyModel {
    // Wildcard import (all public members)
    private import ScalarValues::*;

    // Specific member import
    private import ISQ::MassValue;

    // Nested package import
    private import Common::Units::*;

    // Re-exported import (visible to importers of MyModel)
    public import Common::Types::*;
}

package Common {
    package Types {
        attribute def Region :> ScalarValues::String;
    }

    package Units {
        attribute def Kilowatts :> ScalarValues::Real;
    }
}
```

**Visibility modifiers**:
- `private` - Imported members not re-exported (most common)
- `public` - Imported members re-exported to importers of this package

At the top level of a file (outside any package), imports must be
`private`; a top-level `public import` is reported as
`Top level import must be private`.

## Package Declarations

```sysml
// Regular package
package MyPackage {
    private import ScalarValues::*;
    // contents
}

// Nested package: declare the child inside its parent
package Parent {
    package Child {
        // contents
    }
}

// Refer to the nested package by its qualified name
package Consumer {
    private import Parent::Child::*;
}

// Model library package
library package LibraryName {
    // library contents
}
```

**Declared names are never qualified.** `package Parent::Child { ... }`
is a syntax error (`no viable alternative at input '::'`); use `::` only
to refer to elements, as in imports and type references.

`standard library package` is reserved for the OMG standard libraries;
for your own libraries the validator warns that user library packages
should not be marked as standard.

## Type Definitions

### Attribute Definitions (Data Values)

**Implicitly specializes Base::DataValue.** `attribute def Region;` is
valid; specialize a scalar type (String, Real, Integer, Boolean) when the
values are scalars:

```sysml
private import ScalarValues::*;

attribute def Region :> String;
attribute def CPU :> Real;
attribute def InstanceCount :> Integer;
attribute def IsEnabled :> Boolean;
attribute def ServicePlan :> String;
```

### Part Definitions (Structural Elements)

**Implicitly specializes Parts::Part**

```sysml
private import ScalarValues::*;

attribute def Region :> String;
part def Secret;
part def ContainerImage;

part def CodeEngineProject {
    // Attributes (owned properties)
    attribute name : String;
    attribute region : Region;
    attribute resourceGroup : String;

    // Nested parts (composition)
    part applications : CodeEngineApp[0..*];
    part secrets : Secret[0..*];
}

part def CodeEngineApp {
    attribute cpu : Real;
    attribute memory : String;
    attribute minScale : Integer;
    attribute maxScale : Integer;

    // Reference (not composition)
    ref containerImage : ContainerImage[0..1];
}
```

### Requirement Definitions

A required constraint takes its expression in braces and reaches the
subject's features through the subject (`system.cpu`).

```sysml
private import ScalarValues::*;

part def System {
    attribute cpu : Real;
}

part def Application {
    attribute maxScale : Integer;
}

requirement def PerformanceRequirement {
    doc /* Performance constraints for the system */

    subject system : System;
    require constraint { system.cpu < 2.0 }
}

requirement def ScalabilityRequirement {
    subject app : Application;
    require constraint { app.maxScale >= 10 }
}
```

## Specialization and Typing

### Specialization (`:>`)

Used for inheritance/subtyping:

```sysml
private import ScalarValues::*;

// Attribute definitions
attribute def MyRegion :> String;
attribute def MyNumber :> Real;

// Part definitions
part def BaseComponent;
part def MyComponent :> BaseComponent;

// Explicit part specialization
part def Server;
part def WebServer :> Server {
    attribute protocol : String;
}
```

### Typing (`:`)

Used for typing instances:

```sysml
private import ScalarValues::*;

part def CodeEngineApp;
part def PostgreSQL;

// Attribute instances
attribute name : String;
attribute cpu : Real;
attribute count : Integer;

// Part instances
part myApp : CodeEngineApp;
part database : PostgreSQL;
```

### Redefinition (`:>>`) and Subsetting (`:>`)

On a usage, `:>>` redefines an inherited feature, most often to narrow
it or give it a value. `:>` subsets another feature: the usage's values
are among that feature's values.

```sysml
private import ScalarValues::*;

part def Wheel;

part def Vehicle {
    attribute mass : Real;
    part wheels : Wheel[2..*];
}

part def Car :> Vehicle {
    // Redefinition: narrow an inherited feature
    part :>> wheels : Wheel[4];
}

part myCar : Car {
    // Redefinition: give an inherited attribute a value
    attribute :>> mass = 1500.0;

    // Subsetting: frontLeft is one of the car's wheels
    part frontLeft :> wheels;
}
```

## Multiplicity

```sysml
part def Item;

part items : Item[0..*];        // Zero or more (unbounded)
part primary : Item[1..1];       // Exactly one (default)
part optional : Item[0..1];      // Zero or one (optional)
part several : Item[2..5];       // Between 2 and 5
part atLeastTwo : Item[2..*];    // Two or more

// Default multiplicity is [1..1] if not specified
part single : Item;              // Equivalent to Item[1..1]
```

A redefinition (`:>>`) without a multiplicity keeps the multiplicity of
the feature it redefines. A subsetting usage (`:>`) without a
multiplicity gets the default `[1..1]` (Pilot Implementation 2026-09 and
later; earlier releases kept the subsetted feature's multiplicity).

## Documentation

```sysml
// Single-line documentation
doc /* This is a single-line documentation comment */

// Multi-line documentation
doc
/*
 * This is a multi-line documentation comment.
 * It appears in generated documentation.
 * Use for detailed descriptions.
 */
```

## Composition vs Reference

### Composition (`part`)

Owner contains and controls lifetime:

```sysml
part def Secret;
part def EnvironmentVariable;

part def Application {
    // Composition - app owns these secrets
    part secrets : Secret[0..*];

    // Composition - app owns these environment variables
    part envVars : EnvironmentVariable[0..*];
}
```

### Reference (`ref`)

Points to something owned elsewhere:

```sysml
part def ContainerImage;
part def Database;

part def Application {
    // Reference - app uses external image
    ref containerImage : ContainerImage[0..1];

    // Reference - app uses shared database
    ref database : Database[0..1];
}
```

## Value Assignment

Give an inherited feature a value by **redefining** it with `:>>`.
Writing `attribute name = "...";` in a usage whose definition already
has `name` declares a second `name` instead (the validator warns
`Duplicate of inherited member name`).

```sysml
private import ScalarValues::*;

part def ContainerImage;

part def Application {
    attribute name : String;
    attribute cpu : Real;
    attribute memory : String;
    attribute enabled : Boolean;
    ref containerImage : ContainerImage[0..1];
}

part sharedRegistry {
    part appImage : ContainerImage;
}

part myApp : Application {
    // Literal value assignment
    attribute :>> name = "my-application";
    attribute :>> cpu = 2.0;
    attribute :>> memory = "4G";
    attribute :>> enabled = true;

    // Reference assignment
    ref :>> containerImage = sharedRegistry.appImage;
}
```

In a usage with no definition declaring the feature, `attribute region
= "us-east";` simply declares a new attribute with that value.

## Connections

```sysml
part def Application;
part def Database;
part def Service;

part deployment {
    part brokerApp : Application;
    part database : Database;

    // Explicit connection
    connect brokerApp to database;
}

// With typed connection
connection def ServiceConnection {
    end [1..*] part client : Application;
    end [1] part service : Service;
}

part system {
    part app : Application;
    part api : Service;

    // Ends connect in declaration order: client, then service
    connection appToApi : ServiceConnection connect app to api;
}
```

- A connection usage binds its ends with `connect`. Binding them in a
  body (`end client = app;`) leaves the connection unconnected
  (`Must have at least two related elements`).
- To bind ends by name, write `connect client ::> app to service ::> api`.
- An end's multiplicity goes right after `end`, with a usage keyword:
  `end [1..*] part client : Application;` (each service has one or more
  clients). A multiplicity after the type (`end client :
  Application[1..*];`) draws the warning `End feature must have
  multiplicity 1`.

## Constraints

```sysml
private import ScalarValues::*;

part def Server {
    attribute cpu : Real;
    attribute memory : Real;

    // Inline constraint
    assert constraint cpuMemoryRatio {
        memory / cpu >= 2.0 and memory / cpu <= 8.0
    }
}
```

## Enumerations

Use `enum def` for a fixed set of values. Declare each literal as its
own member, with or without the `enum` keyword:

```sysml
enum def Region {
    enum US_EAST;
    enum US_SOUTH;
}

part def Resource {
    attribute region : Region;
}

part myResource : Resource {
    attribute :>> region = Region::US_EAST;
}
```

Comma-separated literals (`enum def Region { US_EAST, US_SOUTH }`) are a
syntax error (`no viable alternative at input 'US_EAST'`). For an
open-ended set of values, use a string-valued attribute definition
instead: `attribute def RegionName :> String;`.

## Naming Conventions

**Recommended conventions**:

- **Packages**: `CamelCase` (e.g., `IBMCloud`, `ResourceLibrary`)
- **Type definitions**: `CamelCase` (e.g., `CodeEngineProject`, `Region`)
- **Instances**: `camelCase` (e.g., `decisymProject`, `primaryRegion`)
- **Attributes**: `camelCase` (e.g., `resourceGroup`, `minScale`)

## Standard Library Types

**From ScalarValues**:
- `String` - Text values
- `Real` - Floating-point numbers
- `Integer` - Whole numbers
- `Boolean` - true/false values

**Common imports**:

```sysml
private import ScalarValues::*;        // String, Real, Integer, Boolean
private import Base::DataValue;        // Base type of attribute defs (implicit)
private import Parts::Part;            // Base type of part defs (implicit)
```

## Complete Example

```sysml
package IBMCloud {
    private import ScalarValues::*;

    // Value types
    attribute def Region :> String;
    attribute def CPU :> Real;
    attribute def Memory :> String;

    // Resource types
    part def ContainerImage {
        attribute url : String;
    }

    part def CodeEngineApp {
        attribute name : String;
        attribute cpu : CPU;
        attribute memory : Memory;
        attribute minScale : Integer;
        attribute maxScale : Integer;

        ref containerImage : ContainerImage[0..1];

        assert constraint cpuRange {
            cpu >= 0.125 and cpu <= 8.0
        }

        assert constraint scaleRange {
            minScale >= 0 and maxScale <= 250
        }
    }

    // Deployment instance
    part production {
        part brokerApp : CodeEngineApp {
            attribute :>> name = "decisym-broker";
            attribute :>> cpu = 0.125;
            attribute :>> memory = "250M";
            attribute :>> minScale = 0;
            attribute :>> maxScale = 10;
        }
    }
}
```

## Reference

For complete language specification, see: https://www.omg.org/spec/SysML/2.0/
