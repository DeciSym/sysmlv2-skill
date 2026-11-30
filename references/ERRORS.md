# SysML v2 Common Errors and Fixes

Catalog of validation errors and warnings with solutions. Each **Wrong**
example produces the message in its heading, and each **Correct** example
validates cleanly with `validate-sysml`.

## Table of Contents

- [Error: "mismatched input 'import' expecting '}'"](#error-mismatched-input-import-expecting-)
- [Error: "Top level import must be private"](#error-top-level-import-must-be-private)
- [Error: "Couldn't resolve reference to Classifier 'String'"](#error-couldnt-resolve-reference-to-classifier-string)
- [Error: "Couldn't resolve reference to Namespace 'PackageName'"](#error-couldnt-resolve-reference-to-namespace-packagename)
- [Error: "Couldn't resolve reference to Feature 'attributeName'"](#error-couldnt-resolve-reference-to-feature-attributename)
- [Warning: "Duplicate of inherited member name 'name' from CodeEngineApp"](#warning-duplicate-of-inherited-member-name-name-from-codeengineapp)
- [Error: "no viable alternative at input '::'"](#error-no-viable-alternative-at-input-)
- [Error: "no viable alternative at input" (syntax error)](#error-no-viable-alternative-at-input-syntax-error)
- [Error: "extraneous input ';' expecting '}'"](#error-extraneous-input--expecting-)
- [Error: "Must be a valid feature"](#error-must-be-a-valid-feature)
- [Error: "Cannot specialize item definition"](#error-cannot-specialize-item-definition)
- [Error: "Must have a Natural value"](#error-must-have-a-natural-value)
- [Error: "Must have at least two related elements"](#error-must-have-at-least-two-related-elements)
- [Warning: "End feature must have multiplicity 1"](#warning-end-feature-must-have-multiplicity-1)
- [Error: "Must reference a requirement"](#error-must-reference-a-requirement)
- [Validation Best Practices](#validation-best-practices)
- [Quick Fixes Checklist](#quick-fixes-checklist)
- [Reference](#reference)

## Error: "mismatched input 'import' expecting '}'"

**Cause**: Missing visibility modifier on import statement

**Wrong**:
```sysml
package MyPackage {
    import ScalarValues::*;  // Missing visibility modifier
}
```

**Correct**:
```sysml
package MyPackage {
    private import ScalarValues::*;
}
```

**Fix**: Add `private` or `public` before `import`. The same mistake also
reports `no viable alternative at input '::'` on that line; at the top
level of a file it reports `missing EOF at 'import'`.

## Error: "Top level import must be private"

**Cause**: `public import` at the top level of a file (outside any package)

**Wrong**:
```sysml
public import ScalarValues::*;

package MyPackage {
    attribute def Name :> String;
}
```

**Correct**:
```sysml
private import ScalarValues::*;

package MyPackage {
    attribute def Name :> String;
}
```

**Fix**: Make top-level imports `private`. To re-export members, put the
`public import` inside a package.

## Error: "Couldn't resolve reference to Classifier 'String'"

**Cause**: Missing import of ScalarValues library

**Wrong**:
```sysml
package MyPackage {
    attribute def Name :> String;  // String not imported
}
```

**Correct**:
```sysml
package MyPackage {
    private import ScalarValues::*;

    attribute def Name :> String;
}
```

**Fix**: Add `private import ScalarValues::*;` at the top of your package.

## Error: "Couldn't resolve reference to Namespace 'PackageName'"

**Cause**: Imported package doesn't exist, is misspelled, or is declared in
a file that isn't validated with this one

**Wrong**:
```sysml
package MyPackage {
    private import NonExistentPackage::*;  // Package doesn't exist
}
```

**Correct**:
```sysml
package MyPackage {
    private import ScalarValues::*;  // Valid package from standard library
}
```

**Fix**:
1. Check spelling of package name
2. Ensure the package exists in the standard library, in this file, or in
   a file validated before this one in the same command (see
   [Validate Multi-File Models in One Command](#validate-multi-file-models-in-one-command))
3. Verify import path is correct

An unresolved type reports `Couldn't resolve reference to Type 'Name'`,
usually followed by a cascading error such as `An occurrence, item or part
must be typed by occurrence definitions`. Fix the unresolved reference
first.

## Error: "Couldn't resolve reference to Feature 'attributeName'"

**Cause**: Redefining or referencing a feature that the type doesn't have

**Wrong**:
```sysml
package Apps {
    private import ScalarValues::*;

    part def CodeEngineApp {
        attribute name : String;
    }

    part myApp : CodeEngineApp {
        attribute :>> nonexistentAttr = "value";  // Not defined in CodeEngineApp
    }
}
```

**Correct**:
```sysml
package Apps {
    private import ScalarValues::*;

    // First define the attribute in the type
    part def CodeEngineApp {
        attribute name : String;
    }

    // Then give it a value in the instance by redefining it
    part myApp : CodeEngineApp {
        attribute :>> name = "my-app";
    }
}
```

**Fix**: Ensure the attribute is defined in the part definition before
redefining it in an instance.

## Warning: "Duplicate of inherited member name 'name' from CodeEngineApp"

**Cause**: Declaring a feature with the same name as an inherited one
instead of redefining it. This adds a second `name`; the inherited one
gets no value. Warnings don't change the exit status, so look for them in
the output.

**Wrong**:
```sysml
package Apps {
    private import ScalarValues::*;

    part def CodeEngineApp {
        attribute name : String;
    }

    part myApp : CodeEngineApp {
        attribute name = "my-app";  // Declares a new attribute
    }
}
```

**Correct**:
```sysml
package Apps {
    private import ScalarValues::*;

    part def CodeEngineApp {
        attribute name : String;
    }

    part myApp : CodeEngineApp {
        attribute :>> name = "my-app";  // Redefines the inherited attribute
    }
}
```

**Fix**: Redefine with `:>>` (`attribute :>> name = "my-app";`, or the
short form `:>> name = "my-app";`).

## Error: "no viable alternative at input '::'"

**Cause**: Qualified name in a declaration. Declared names are simple
names; `::` appears only in references.

**Wrong**:
```sysml
package Parent::Child {
}
```

**Correct**:
```sysml
package Parent {
    package Child {
    }
}
```

**Fix**: Declare the element inside its parent and refer to it as
`Parent::Child`. An import missing its visibility modifier also reports
this message, together with `mismatched input 'import' expecting '}'`.

## Error: "no viable alternative at input" (syntax error)

**Cause**: The parser can't match the text at the reported token. Common
causes:
- Comma-separated enumeration literals
- Missing `;` (reported at the following token, often `}`)
- A keyword used as a name (for example `attribute end : String;`)
- Constraint expression not in braces (`require constraint : cpu < 2.0;`)

**Wrong**:
```sysml
enum def Region {
    US_EAST, US_SOUTH  // Literals are separate members, not a list
}
```

**Correct**:
```sysml
enum def Region {
    enum US_EAST;
    enum US_SOUTH;
}
```

**Fix**: Check the syntax at the reported line and column. Enumerations
are supported: declare each literal as its own member. Write constraint
expressions in braces: `require constraint { system.cpu < 2.0 }`.

## Error: "extraneous input ';' expecting '}'"

**Cause**: A token the parser doesn't expect at that point, such as a
stray `;`. An extra closing brace reports `extraneous input '}' expecting
EOF`.

**Wrong**:
```sysml
package MyPackage {
    private import ScalarValues::*;

    part def Server {
        attribute cpu : Real;;  // Stray semicolon
    }
}
```

**Correct**:
```sysml
package MyPackage {
    private import ScalarValues::*;

    part def Server {
        attribute cpu : Real;
    }
}
```

**Fix**: Remove the extra token at the reported position and check that
braces balance.

## Error: "Must be a valid feature"

**Cause**: Using `=` for typing instead of `:`. `=` binds a value, so
`attribute name = String;` tries to use the type `String` as a value.

**Wrong**:
```sysml
package MyPackage {
    private import ScalarValues::*;

    part def Config {
        attribute name = String;  // Using = for typing (should be :)
    }
}
```

**Correct**:
```sysml
package MyPackage {
    private import ScalarValues::*;

    part def Config {
        // Use : for typing
        attribute name : String;

        // Use = for value assignment
        attribute label = "my-value";

        // Or both
        attribute region : String = "default-value";
    }
}
```

**Fix**:
- Use `:` to specify type
- Use `=` to assign value

## Error: "Cannot specialize item definition"

**Cause**: An attribute definition specializing a part (or item)
definition. The reverse, a part definition specializing an attribute
definition, reports `Cannot specialize attribute definition`.

**Wrong**:
```sysml
package Vehicles {
    part def Engine;
    attribute def Power :> Engine;  // attribute def can't specialize a part def
}
```

**Correct**:
```sysml
package Vehicles {
    private import ScalarValues::*;

    attribute def Power :> Real;

    part def Engine {
        attribute power : Power;
    }
}
```

**Fix**: Specialize a definition of the same kind, or relate the two
through a feature (as `power` above). A definition with no
specialization is fine: `attribute def Region;` and `part def
MyComponent;` implicitly specialize `Base::DataValue` and `Parts::Part`.

## Error: "Must have a Natural value"

**Cause**: A multiplicity bound that isn't a natural number, such as a
real or string literal

**Wrong**:
```sysml
package Inventory {
    part def Item;

    part def Container {
        part items : Item[1.5];  // Bounds must be natural numbers
    }
}
```

**Correct**:
```sysml
package Inventory {
    private import ScalarValues::*;

    part def Item;

    part def Container {
        attribute capacity : Natural = 4;

        part items : Item[0..*];      // Literal bounds or *
        part several : Item[2..5];     // Literal range
        part slots : Item[capacity];   // Natural-valued expression
    }
}
```

**Fix**: Use natural-number literals, `*`, or an expression that
evaluates to a `Natural`.

## Error: "Must have at least two related elements"

**Cause**: A connection usage that doesn't connect anything, such as one
that binds its ends in a body

**Wrong**:
```sysml
package Network {
    part def Application;
    part def Service;

    connection def ServiceConnection {
        end part client : Application;
        end part service : Service;
    }

    part system {
        part app : Application;
        part api : Service;

        connection appToApi : ServiceConnection {
            end client = app;  // Doesn't connect anything
            end service = api;
        }
    }
}
```

**Correct**:
```sysml
package Network {
    part def Application;
    part def Service;

    connection def ServiceConnection {
        end part client : Application;
        end part service : Service;
    }

    part system {
        part app : Application;
        part api : Service;

        connection appToApi : ServiceConnection connect app to api;
    }
}
```

**Fix**: Connect the ends with `connect`, in end order, or by name:
`connect client ::> app to service ::> api`.

## Warning: "End feature must have multiplicity 1"

**Cause**: A multiplicity written after the type of a connection end

**Wrong**:
```sysml
package Network {
    part def Application;
    part def Service;

    connection def ServiceConnection {
        end client : Application[1..*];  // Multiplicity after the type
        end service : Service;
    }
}
```

**Correct**:
```sysml
package Network {
    part def Application;
    part def Service;

    connection def ServiceConnection {
        end [1..*] part client : Application;
        end [1] part service : Service;
    }
}
```

**Fix**: Put the multiplicity right after `end` and include the usage
keyword: `end [1..*] part client : Application;`.

## Error: "Must reference a requirement"

**Cause**: `satisfy` written as a usage with a body. It is reported along
with `Couldn't resolve reference to Feature 'scalabilityReq'` and
`Must reference a constraint`.

**Wrong**:
```sysml
package Scaling {
    private import ScalarValues::*;

    part def Application {
        attribute maxScale : Integer;
    }

    requirement def ScalabilityRequirement {
        subject app : Application;
        require constraint { app.maxScale >= 10 }
    }

    part production {
        part webApp : Application {
            attribute :>> maxScale = 100;
        }

        satisfy scalabilityReq : ScalabilityRequirement {
            subject app = webApp;
        }
    }
}
```

**Correct**:
```sysml
package Scaling {
    private import ScalarValues::*;

    part def Application {
        attribute maxScale : Integer;
    }

    requirement def ScalabilityRequirement {
        subject app : Application;
        require constraint { app.maxScale >= 10 }
    }

    part production {
        part webApp : Application {
            attribute :>> maxScale = 100;
        }

        satisfy requirement scalabilityReq : ScalabilityRequirement by webApp;
    }
}
```

**Fix**: Write `satisfy requirement <name> : <RequirementDef> by
<subject>;`.

## Validation Best Practices

### Run Validator After Every Change

```bash
validate-sysml my-model.sysml && echo "Valid!"
```

The exit status is non-zero only for errors. Warnings such as
`Duplicate of inherited member name` still print; fix them too.

### Validate Multi-File Models in One Command

```bash
# Dependencies first: each file sees the packages of the files before it
validate-sysml value-types.sysml resource-library.sysml deployment.sysml
```

A file validated on its own can't see other files, so its imports of
them fail to resolve. A directory argument validates its `.sysml` files
in sorted path order; name files so that order matches dependency order
(for example `01-value-types.sysml`).

### Check Standard Library for Syntax Examples

The validator build includes the standard library, in
`<sysmlv2-validator>/target/sysml-download/sysml/sysml.library`. It is
also online at
https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation/tree/master/sysml.library.

```bash
LIB=/path/to/sysmlv2-validator/target/sysml-download/sysml/sysml.library

# Find examples of specific constructs
grep -r "attribute def" "$LIB/Domain Libraries/"
grep -r "enum def" "$LIB/Domain Libraries/"
grep -r "connection def" "$LIB/Systems Library/"
```

### Read Error Messages Carefully

Error format: `filename:line:column: error: message`

```
ibm-cloud-library.sysml:15:5: error: Couldn't resolve reference to Classifier 'String'
```

This means:
- File: `ibm-cloud-library.sysml`
- Line: 15
- Column: 5
- Issue: Type `String` cannot be resolved (missing import)

Fix the first error first: an unresolved reference is often followed by
cascading errors (such as `An attribute must be typed by attribute
definitions`) that go away once it resolves.

### Use Official Examples

Check the normative example model: https://www.omg.org/cgi-bin/doc?ptc/25-04-31.sysml

This file contains correct syntax for all language features.

## Quick Fixes Checklist

When you encounter an error:

1. ✅ Check for missing visibility modifier on imports (top-level imports must be `private`)
2. ✅ Verify `ScalarValues::*` is imported
3. ✅ Declare names unqualified; nest packages instead of `package A::B`
4. ✅ Redefine inherited features with `:>>` to give them values
5. ✅ Use `:` for typing, `=` for assignment
6. ✅ Connect connection ends with `connect a to b`
7. ✅ Check spelling and import paths
8. ✅ Validate multi-file models in one command, dependencies first

## Reference

For complete validation workflow, see [SKILL.md](../SKILL.md).
For syntax rules, see [SYNTAX.md](SYNTAX.md).
