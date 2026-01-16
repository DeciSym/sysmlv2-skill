---
name: sysmlv2
description: SysML v2 systems modeling for infrastructure architecture. Use when working with .sysml files, systems modeling, architecture documentation, or SysON. Provides syntax reference, validation workflow, and best practices from OMG specifications.
allowed-tools: Bash, Read, Edit, Write, Grep, Glob, WebFetch
---

# SysML v2 Systems Modeling

Authoritative guidance for creating valid SysML v2 models with correct syntax, proper type hierarchies, and integration with validation tools.

## Core Principle

**SysML v2 is a textual modeling language with formal syntax.** Always validate models with the command-line validator before importing into SysON or committing to version control. The language is defined by OMG specifications, implemented by Eclipse tooling, and must follow strict KerML (Kernel Modeling Language) metamodel rules.

## Essential References

**Primary Sources** (in order of authority):

1. **OMG SysML v2 Specification**: https://www.omg.org/spec/SysML/2.0/
   - Official language specification
   - Normative example model: https://www.omg.org/cgi-bin/doc?ptc/25-04-31.sysml

2. **SysML v2 Pilot Implementation**: https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation
   - Reference implementation with parser and validator
   - Local JAR: `~/opt/jupyter-sysml-kernel-0.52.1/sysml/jupyter-sysml-kernel-0.52.1-all.jar`

3. **SysML v2 Release Repository**: https://github.com/Systems-Modeling/SysML-v2-Release
   - Standard library models: `~/opt/jupyter-sysml-kernel-0.52.1/sysml/sysml.library/`

4. **Eclipse SysON**: https://doc.mbse-syson.org/ (web-based graphical modeling)

5. **SysML v2 Lab**: https://www.sysmlv2lab.com/lab (online interactive environment)

**For detailed syntax rules**: See `SYNTAX.md` in this skill
**For error troubleshooting**: See `ERRORS.md` in this skill
**For common patterns**: See `PATTERNS.md` in this skill

## Validation Workflow

**CRITICAL: Always validate before committing or importing to SysON**

```bash
# From doc/sysmlv2 directory
./validate-sysml.sh *.sysml

# Exit code 0 = valid, 1 = errors found
# Errors show as: filename:line:column: error: message
```

## Top 3 Critical Rules

1. **Always add visibility modifier to imports**: `private import ScalarValues::*;` (NOT `import ScalarValues::*;`)
2. **Attribute defs must specialize**: `attribute def Region :> String;` (NOT `attribute def Region;`)
3. **Import ScalarValues for basic types**: String, Real, Integer, Boolean all require this import

**For complete syntax reference**: See `SYNTAX.md`
**For error troubleshooting**: See `ERRORS.md`
**For common patterns**: See `PATTERNS.md`

## Integration Workflows

**SysON (visual modeling)**: Start with `docker compose up -d` in doc/sysmlv2, access http://localhost:8080

**Terraform (architecture-first)**: Model in SysML → Validate → Implement in Terraform → Verify match

## When to Use This Skill

Activate when:
- Writing or modifying .sysml files
- Validating SysML v2 models
- Fixing syntax or validation errors
- Working with SysON or Eclipse SysML tools
- User mentions "sysml", "systems modeling", "architecture model"
- Working in `doc/sysmlv2/` directory

Do NOT activate when:
- User asks general systems engineering questions unrelated to SysML v2 syntax
- Working with SysML v1 or other modeling languages
- User needs UML diagrams (not SysML v2)
- Question is about modeling theory, not implementation
