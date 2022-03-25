The test suite is located inside the `tests/` folder.  
There are five test categories in the AZSLc test suite:  
1. Syntax tests
2. Semantic tests
3. Emission tests
4. Samples tests
5. Advanced tests

# Syntax Tests
In a syntax test, AZSLc is executed with the `--syntax` command line argument on all `.azsl` files located inside the `tests/Syntax/` folder.  
Simply create a `.azsl` file in the `tests/Syntax/` and it will be automatically picked up by the test suite and validated by the return code, which should be 0 for a successful result.  
Alternatively, when expecting syntax errors, the `.azsl` file should be created inside the `tests/Syntax/AsErrors/` folder. In this case the test suite expects an error code different than 0 for it to pass.  
  
# Semantic Tests
In a semantic test, AZSLc is executed with the `--semantic` command line argument on all `.azsl` files located inside the `tests/Semantic/` folder.  
Simply create a `.azsl` file in the `tests/Semantic/` and it will be automatically picked up by the test suite and validated by the return code, which should be 0 for a successful result.  
Alternatively, when expecting syntax errors, the `.azsl` file should be created inside the `tests/Semantic/AsErrors/` folder. In this case the test suite expects a **specific** error code that must be different than 0 for it to pass. The **specific** error code is defined by adding a comment in the `.azsl` file with the following pattern: `#EC <code>`, where `<code>` is just an integer. Example, from the file `tests/Semantic/AsErrors/typealias-selfrefer.azsl`:  
```
typealias X = X;  // #EC 36
```
In the example, above, it is expected that AZSLc fails semantic validation with error code **36**.  
  
# Emission tests
An emission test that is expected to run successfully is made of two files located inside the `tests/Emission/` folder: A `<name>.azsl` file and a `<name>.txt` file, where `<name>` is the same for both files.  
The content of `<name>.txt` is nothing more that a series of expected output strings that will be matched to exist when `<name>.azsl` is compiled using an **optional** list of command line arguments. The **optional** command line arguments used by AZSLc for each test are defined by the following comment inside the `<name>.txt` file:  
```
/*
    Cmdargs: ['<arg1>', '<arg2>', ... , '<argN>']
*/
```
Example from `tests/Emission/RootSigSpace.txt`:
```
/*
    Cmdargs: ['--use-spaces', '--root-sig', '--namespace', 'dx']
*/
"CBV ( b0 , space = 0"
"CBV ( b0 , space = 2"
"CBV ( b0 , space = 3"
...
```
In the example above, AZSLc will be invoked to compile `tests/Emission/RootSigSpace.azsl` with the given command line arguments, and the output is compared against the lines listed `tests/Emission/RootSigSpace.txt`.  

Alternatively, if an emission test is expected to fail with a particular error code, then simply create the `.azsl` file inside the `test/Emission/AsErrors/` folder. And, just like mentioned above for the **Semantic** tests, add a `#EC <code>` comment inside the `.azsl` file with the expected error code.  

# Samples Tests
`.azsl` files located inside the `test/Samples/` will be expected to be compiled successfully with error code 0, with no additional command line arguments. 
`.azsl` files located in the `test/Samples/AsError` folder, are expected to fail with a specific error code, listed as a comment with the format `#EC <code>`, just like explained in both **Semantic** & **Semantic** test sections.  
  
# Advanced Tests
Custom (advanced) tests can be added as regular python `*.py` files in the `tests/Advanced/` folder. The only requirement is that the python file behaves as a module with a public function `doTests` as follows:  
```python
def doTests(compiler: str, silent: bool, azdxcpath: str):
    """
    @param compiler Fully qualified path of the azslc executable.
    @param silent If true, the test is not supposed to print status or warning data to the console.
    @param azdxcpath Optional, fully qualified path of the DirectXShaderCompiler executable. Most tests don't use this.
    @returns None
    @remarks The test is supposed to add success counts in the global variable @result, and failure counts in the global variable @resultFailed
    """
    global result
    global resultFailed

    ... For each successful test...
    result += 1
    ... Else ...
    resultFailed += 1
    
```



