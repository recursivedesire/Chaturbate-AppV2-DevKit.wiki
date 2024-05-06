# TypeScript Macros Plugin: Preprocessor Functionality

The `macro-plugin` extends our development kit by introducing TypeScript macro capabilities, which allow developers to execute code at compile-time, similar to C++ macros. This is particularly useful for performing compile-time computations or configuring parts of the codebase without shipping macro functions in the runtime bundle.

## Defining and Using Macros

Macros are defined as standard functions but must be prefixed with `MACRO_` to distinguish them from regular runtime functions. During the build process, these functions are evaluated, and their invocation is replaced with the result directly in the code.

**Example Definitions**:

```javascript
function MACRO_woArgs() {
	return "Hello World!";
}

function MACRO_wArgs(a, b) {
	return a + b;
}
```

## Macro Invocation and Execution

When a macro function is called within the code, the `macro-plugin` processes the invocation by executing the macro at compile-time and replacing the function call with its literal result.

**Usage Example**:

```javascript
console.log(MACRO_woArgs()); // Replaced with console.log("Hello World!");
console.log(MACRO_wArgs(1, 2)); // Replaced with console.log(3);
```

## Implementation Details

1. **Macro Storage**: The plugin first stores all macro function definitions encountered during the traversal of the AST (Abstract Syntax Tree).
2. **Macro Evaluation**: During a second pass, calls to these macro functions are replaced by evaluating the stored function body with provided arguments (which must be literals).
3. **Cleanup**: In a final pass, all macro definitions are removed from the code to ensure they do not appear in the output bundle.

**Note**: The current implementation requires that all arguments to macros be literals due to the complexity of handling types in compile-time evaluation. Future versions may extend support for more complex argument types.

## Integration with Existing Plugins

The `macro-plugin` is designed to be compatible with the `devportal-compat-plugin`, and

 both can be included in the Babel transformation pipeline. To ensure full compatibility and proper sequencing, make sure the `macro-plugin` is loaded after any plugins that might preprocess the code where macros are defined or called.

```javascript
plugins: [
    // Other plugins...
    "./devportal-compat-plugin",
    "./macro-plugin"
]
```

By incorporating the TypeScript macros functionality, developers can optimize their codebase by precomputing values and configurations without leaving artifacts in the production output, enhancing both performance and security.
