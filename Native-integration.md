Grumpy allows you to access Go functions, variables and types directly from Python by importing Go packages similar to normal Python modules. The symbols accessed via "native imports" are normal Python objects that have methods and can be passed around just like any other object.

## Go Functions

Conceptually, all Go imports are imported from the `__go__` package. For example:

    from __go__.encoding.hex import Dump
    print Dump('foobar')

Conversions between primitive Python types and Go types (for the most part) happen implicitly. For example, the Dump() function called above takes []byte, but since it is convertible from string, the call works.

The following snippet demonstrates two capabilities of Grumpy native integration. First, Go methods are available on wrapped types as Python methods. Second, multiple return values from Go functions are converted to tuples in Python:

    from __go__.time import Now
    print Now().Date()

The code above will print a tuple containing (year, month, day), like: `(2017, 6, 2)`.

## Limitations

### Package members must be individually imported

It is not currently possible to import whole packages. For example, this is not legal:

    from __go__ import fmt
    fmt.Println('foo')

Each symbol must be imported explicitly, like this:

    from __go__.fmt import Println
    Println('foo')

The reason for this limitation is that the Python import translates into a Go import of the module plus a call to `reflect.ValueOf()` to wrap each object being imported. Since the code generator has no knowledge of what's contained in a package, and there's no way to dynamically enumerate the contents of a Go package, each symbol must be explicitly imported.

### Type imports must be prefixed

It is possible to import types, but the name of the type being imported must be prefixed with `type_`. Because the expression `reflect.ValueOf(package.Type)` is nonsensical, the code generator must generate a different expression to wrap Go types. And (again) because package contents are not known to the compiler, we need to annotate the import so that the generated code work correctly.

Since all public Go package members have upper case names, this does not conflict with any valid names exported by Go packages.

### Python objects implement no Go interfaces

Python types are defined dynamically at runtime and do not have corresponding Go static types. Therefore, they cannot implement Go interfaces.

It may be technically possible to support this by generating a stub type in Go for each interface that wraps an arbitrary Python object and forwards Go method calls to Python methods of the same name, there would still be edge cases that wouldn't work well. For example, passing a Python object through to a function taking interface{}, which in turn passes the object through to a function taking a non-empty interface would not work correctly.